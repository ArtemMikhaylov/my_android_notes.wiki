Изучаем Java, p.561

```java
void getSongs() {
    try {
        File file = new File("SongList.txt");
        BufferedReader reader = new BufferedReader(new FileReader(file));
        String line = null;
        while((line = reader.readLine()) != null) {
            addSong(line);
        }
    } catch(Exception ex) {
        ex.printStackTrace();
    }
}

void addSong(String lineToParse) {
        String[] tokens = lineToParse.split("/");   // Nirvana/Rape Me
        songList.add(tokens[0]);
    }
```


```java
/**
     *   переменные, используемые для предварительной отправки (не отправленных) заметок, при выгрузке всех заметок или событий
     */
    private int iteration;
    private int countOfNotesThatWaitingForDelivery;
    private int countOfMadeRequests;
    private int countOfFailRequests;
    private OperationCallback<ArrayList<Note>> gettingNoteCallback;
    private ArrayList<Note> notesThatWaitingForDelivery;
    private OperationCallback<ArrayList<Event>> gettingEventsCallback;
    private int request;

    public void getNotes(Context context, final OperationCallback<ArrayList<Note>> callback) {
        request = Constants.REQUEST_GET_NOTES;
        gettingNoteCallback = callback;
        gettingNoteCallback.notifyStart();
        sendWatingForDeliveryNotes(context);
    }

    private void requestForNotes(final OperationCallback<ArrayList<Note>> callback) {
        RequestParams params = new RequestParams();
        params.put("action",get_notes);
        params.put("session_id",UnfoHelper.tmp_user.session);
        params.put("action_id", String.valueOf(UnfoHelper.tmp_user.id_action));

        client.get(API,params,new AsyncHttpResponseHandler(){

            @Override
            public void onSuccess(String s) {
                Log.d(UnfoHelper.LOG_TAG,s);
                ArrayList<Note> result = new ArrayList<Note>();
                try {
                    DBManager.getInstance().getHelper().clearNotesTable();
                    result = Note.createNotesFromJson(s);
                } catch (Exception e) {
                    e.printStackTrace();
                }
                callback.notifyCompleted(result);
            }

            @Override
            public void onFailure(Throwable throwable, String s) {
                callback.notifyError(new Exception(s));
            }
        });
    }

    public void getEvents(Context con, final OperationCallback<ArrayList<Event>> callback) {
        request = Constants.REQUEST_GET_EVENTS;
        gettingEventsCallback = callback;
        gettingEventsCallback.notifyStart();
//        sendWatingForDeliveryNotes();
        requestForEvents(con, gettingEventsCallback);
    }

    private void requestForEvents(Context context, final OperationCallback<ArrayList<Event>> callback) {
        RequestParams params = new RequestParams();
        params.put("action", get_events);
        if(UnfoHelper.session_id!= null && UnfoHelper.session_id.length() > 0)
            params.put("session_id", UnfoHelper.session_id);
        if(UnfoHelper.isRusLocation(context))
            params.put("lang", "ru");
        else
            params.put("lang", "en");

        client.get(API, params, new AsyncHttpResponseHandler() {

            @Override
            public void onSuccess(String s) {
                Log.d(UnfoHelper.LOG_TAG,s);
                parseEvents(s, callback);
            }

            @Override
            public void onFailure(Throwable throwable, String s) {
                callback.notifyError(new Exception(s));
            }
        });
    }

    private void parseEvents(String s, final  OperationCallback<ArrayList<Event>> callback) {
        new AsyncTask<String, Void, ArrayList<Event>>() {

            @Override
            protected ArrayList<Event> doInBackground(String... strings) {
                ArrayList<Event> events = null;
                try {
                    Hall.createHallsFromJson(strings[0]);
                    Segment.createSegmentsFromJson(strings[0]);
                    events = Event.createEventsFromJson(strings[0]);
                    UnfoHelper.res=true;
                } catch (Exception e) {
                    e.printStackTrace();
                    UnfoHelper.res=false;
                }
                return events;
            }

            @Override
            protected void onPostExecute(ArrayList<Event> result) {
                callback.notifyCompleted(result);
            }

        }.execute(s);

    }

    private void sendWatingForDeliveryNotes(Context context) {
        notesThatWaitingForDelivery = DataSource.getNotesThatWaitingForDelivery();
        if(notesThatWaitingForDelivery != null && notesThatWaitingForDelivery.size() > 0) {
            countOfNotesThatWaitingForDelivery = notesThatWaitingForDelivery.size();
            iteration = 0;
            countOfMadeRequests = 0;
            countOfFailRequests = 0;
            checkAreAllWaitingNotesDelivered(context);
        } else {
            if(request == Constants.REQUEST_GET_NOTES)
                requestForNotes(gettingNoteCallback);
            if(request == Constants.REQUEST_GET_EVENTS)
                requestForEvents(context, gettingEventsCallback);
        }
    }

    private void checkAreAllWaitingNotesDelivered(Context context) {
        if(countOfNotesThatWaitingForDelivery == countOfMadeRequests) {
            if(countOfFailRequests == 0) {
                if(request == Constants.REQUEST_GET_NOTES)
                    requestForNotes(gettingNoteCallback);
                if(request == Constants.REQUEST_GET_EVENTS)
                    requestForEvents(context, gettingEventsCallback);
            } else {
                if(request == Constants.REQUEST_GET_NOTES)
                    gettingNoteCallback.notifyError(new Exception("Не удалось отправить заметки, ожидающие отправки из БД"));
                if(request == Constants.REQUEST_GET_EVENTS)
                    gettingEventsCallback.notifyError(new Exception("Не удалось отправить заметки, ожидающие отправки из БД"));
            }
        } else {
            requestToAddNote(context, notesThatWaitingForDelivery.get(iteration));
            iteration++;
        }
    }

    private void requestToAddNote(final Context context, final Note note) {
        countOfMadeRequests++;
        RequestParams params = new RequestParams();
        params.put("action",add_note);
        params.put("session_id",UnfoHelper.tmp_user.session);
        params.put("action_id", String.valueOf(UnfoHelper.tmp_user.id_action));
        if(note.getEvent() != null)
            params.put("event_id", note.getEvent().id.toString());
        params.put("desc", note.getDescription());
        params.put("header", note.getHeader());
        params.put("date", note.getDate());

        client.get(API,params,new AsyncHttpResponseHandler(){

            @Override
            public void onSuccess(String s) {
                Log.d(UnfoHelper.LOG_TAG,s);
                UnFoJSONParser parser = new UnFoJSONParser(s);
                Integer result = parser.getIntValue();
                if(result == 0) {
                    countOfFailRequests++;
                } else {
                    note.setServerId(result);
                    Note.updateNote(note);
                }
                checkAreAllWaitingNotesDelivered(context);
            }

            @Override
            public void onFailure(Throwable throwable, String s) {
                countOfFailRequests++;
                checkAreAllWaitingNotesDelivered(context);
            }
        });
    }
```