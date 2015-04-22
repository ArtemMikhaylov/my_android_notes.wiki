* [emilsjolander/StickyListHeaders](https://github.com/emilsjolander/StickyListHeaders)

```groovy
compile 'se.emilsjolander:stickylistheaders:2.6.0'
```
Последнюю версию можно посмотреь на [maven repository](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22se.emilsjolander%22%20AND%20a%3A%22stickylistheaders%22)

```xml
<se.emilsjolander.stickylistheaders.StickyListHeadersListView
        android:id="@+id/list"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:divider="@android:color/transparent"  
        android:dividerHeight="0dp"/>
```

```java
StickyListHeadersListView listView;
View header, footer;
ArrayList<Question> questions;

listView = (StickyListHeadersListView) findViewById(R.id.list);
listView.setAreHeadersSticky(false); //to stick header to top or not (default true) 

header = getLayoutInflater().inflate(R.layout.voting_header, null, false);
footer = getLayoutInflater().inflate(R.layout.voting_footer, null, false);
listView.addHeaderView(header, null, false);
listView.addFooterView(footer, null, false);
adapter = new QuestionsAdapter(this, questions);
listView.setAdapter(adapter);
```

```java
public class QuestionsAdapter extends BaseAdapter implements StickyListHeadersAdapter {
    private ArrayList<Question> questions;
    Context context;

    public QuestionsAdapter(Context context, ArrayList<Question> questions) {
        this.questions = questions;
        this.context = context;
    }

    public void setData(ArrayList<Question> questions) {
        this.questions = questions;
        notifyDataSetChanged();
    }

    @Override
    public int getCount() {
        return questions.size();
    }

    @Override
    public Object getItem(int position) {
        return questions.get(position);
    }

    @Override
    public long getItemId(int position) {
        return position;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        QuestionItem questionItem = (QuestionItem) convertView;
        if (questionItem == null) {
            questionItem = new QuestionItem(context, questions.get(position), canVote, isClickable);
        } else {
            questionItem.updateLayout(questions.get(position), isClickable);
        }
        return questionItem;
    }

    @Override
    public View getHeaderView(int i, View view, ViewGroup viewGroup) {
        QuestionsListHeaderItem header = (QuestionsListHeaderItem) view;
        Agenda agenda = getAgendaForHeader(i);
        if(header == null) {
            header = new QuestionsListHeaderItem(context, agenda == null ? "" : agenda.title);
        } else {
            header.updateLayout(agenda == null ? "" : agenda.title);
        }
        return header;
    }

    @Override
    public long getHeaderId(int i) {
        return questions.get(i).questionsGroupId;
    }

    @Override  //if don't want solid item clickable
    public boolean isEnabled(int position) {
        return false;
    }
}
```

```java
public class ChatItem extends LinearLayout {
    private TextView messIn;
    private ChatMessage message;

    public ChatItem(Context context, ChatMessage message) {
        super(context);
        LayoutInflater inflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        inflater.inflate(R.layout.chat_list_item, this, true);
        init();
        updateLayout(message);
    }

    private void init() {
        messIn = (TextView) findViewById(R.id.messIn);
    }

    public void updateLayout(ChatMessage message) {
        this.message = message;
        setVisibilities();
        setData();
    }
    
}
```