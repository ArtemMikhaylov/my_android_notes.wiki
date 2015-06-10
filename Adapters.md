**See Also**
* [RecyclerView  Adapter](https://github.com/ArtemMikhaylov/my/wiki/RecyclerView,-CardView)

Typical adapter for ListView
```java
public class RecordsAdapter extends BaseAdapter {
    private ArrayList<Record> records;
    private Context context;

    public RecordsAdapter(Context context, ArrayList<Record> records) {
        this.context = context;
        this.records = records;
    }

    public void setData(ArrayList<Record> records) {
        this.records = records;
        notifyDataSetChanged();
    }

    @Override
    public int getCount() {
        return records.size();
    }

    @Override
    public Object getItem(int position) {
        return records.get(position);
    }

    @Override
    public long getItemId(int position) {
        return position;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        RecordItem recordItem = (RecordItem) convertView;
        if(recordItem == null) {
            recordItem = new RecordItem(context, records.get(position));
        } else {
            recordItem.updateItem(records.get(position));
        }
        return recordItem;
    }
}
```
Tipical Item
```java
public class ChatItem extends LinearLayout {
    private TextView messIn, dateIn, messOut, dateOut;
    private ChatMessage message;

    public ChatItem(Context context, ChatMessage message) {
        super(context);
        LayoutInflater inflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        inflater.inflate(R.layout.chat_list_item, this, true);
        init();
        updateItem(message);
    }

    private void init() {
        messIn = (TextView) findViewById(R.id.messIn);
        dateIn = (TextView) findViewById(R.id.dateIn);
        messOut = (TextView) findViewById(R.id.messOut);
        dateOut = (TextView) findViewById(R.id.dateOut);
    }

    public void updateItem(ChatMessage message) {
        this.message = message;
        setVisibilities();
        setData();
    }
    ...
}
```
To set list items not clickable, ovverride this method in adapter
```java
@Override
    public boolean isEnabled(int position) {
        return false;
    }
```
### ArrayAdapter
http://www.vogella.com/tutorials/AndroidSQLite/article.html
```java
adapter.remove(comment);
```