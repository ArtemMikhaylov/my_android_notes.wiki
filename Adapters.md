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