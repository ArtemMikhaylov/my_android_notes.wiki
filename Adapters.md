**See Also**
* [RecyclerView  Adapter](https://github.com/ArtemMikhaylov/my/wiki/RecyclerView,-CardView)

Typical adapter for ListView
```java
import android.content.Context;
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseAdapter;

import java.util.ArrayList;

public class StepsAdapter extends BaseAdapter {
    private ArrayList<Step> data;
    private Context context;

    public StepsAdapter(Context context, ArrayList<Step> data) {
        this.context = context;
        this.data = data;
    }

    public void setData(ArrayList<Step> data) {
        this.data = data;
        notifyDataSetChanged();
    }

    @Override
    public int getCount() {
        return data.size();
    }

    @Override
    public Object getItem(int position) {
        return data.get(position);
    }

    @Override
    public long getItemId(int position) {
        return position;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        StepItem item = (StepItem) convertView;
        if(item == null) {
            item = new StepItem(context);
        }
        item.setData(data.get(position));
        return item;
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