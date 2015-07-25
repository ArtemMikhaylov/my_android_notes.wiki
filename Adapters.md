**See Also**
* [RecyclerView  Adapter](https://github.com/ArtemMikhaylov/my_android_notes/wiki/RecyclerView,-CardView,-SwipeRefreshLayout)

**Page navigation**
* [Typical adapter for listView with OnItemClickListener](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Adapters#typical-adapter-for-listview-with-onitemclicklistener)
* [Typical item for listView with OnItemClickListener](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Adapters#typical-item-for-listview-with-onitemclicklistener)
* [ArrayAdapter](https://github.com/ArtemMikhaylov/my_android_notes/wiki/Adapters#arrayadapter)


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
Typical Item for listView
```java
import android.content.Context;
import android.view.LayoutInflater;
import android.widget.LinearLayout;
import android.widget.TextView;

import ru.hemdal.R;
import ru.hemdal.models.Step;

public class StepItem  extends LinearLayout {
    private TextView tvName;
    private Step step;

    public StepItem(Context context) {
        super(context);
        LayoutInflater inflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        inflater.inflate(R.layout.item_step, this, true);
        init();
    }

    private void init() {
        tvName = (TextView) findViewById(R.id.tvName);
    }

    public void setData(Step step) {
        this.step = step;
        tvName.setText(step.name);
    }

}
```
To set list items not clickable, ovverride this method in adapter
```java
@Override
    public boolean isEnabled(int position) {
        return false;
    }
```

### Typical adapter for listView with OnItemClickListener
```java
import android.content.Context;
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseAdapter;

import java.util.ArrayList;

public class StepsAdapter extends BaseAdapter {
    private ArrayList<Step> data;
    private Context context;
    private StepItem.OnItemClickListener listener;

    public StepsAdapter(Context context, ArrayList<Step> data, StepItem.OnItemClickListener listener) {
        this.context = context;
        this.data = data;
        this.listener = listener;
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
            item = new StepItem(context, listener);
        }
        item.setData(data.get(position), position);
        return item;
    }
}
```

### Typical item for listView with OnItemClickListener
```java
import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.widget.LinearLayout;
import android.widget.TextView;

public class StepItem  extends LinearLayout {
    private TextView tvName;
    private Step step;
    private int position;
    private OnItemClickListener listener;

    public StepItem(Context context, OnItemClickListener listener) {
        super(context);
        LayoutInflater inflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        inflater.inflate(R.layout.item_step, this, true);
        this.listener = listener;
        init();
    }

    private void init() {
        tvName = (TextView) findViewById(R.id.tvName);
        setOnClickListener(new OnClickListener() {
            @Override
            public void onClick(View v) {
                if(listener != null) listener.onClick(step, position);
            }
        });
    }

    public void setData(Step step, int position) {
        this.step = step;
        this.position = position;
        tvName.setText(step.name);
    }

    public interface OnItemClickListener {
        void onClick(Step step, int position);
    }

}
```

### ArrayAdapter
http://www.vogella.com/tutorials/AndroidSQLite/article.html
```java
adapter.remove(comment);
```