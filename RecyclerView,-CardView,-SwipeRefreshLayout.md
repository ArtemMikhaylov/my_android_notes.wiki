* [Внедряем материальный дизайн](http://habrahabr.ru/company/surfingbird/blog/244387/)
* [**Creating Lists and Cards**](http://developer.android.com/training/material/lists-cards.html)
* [Встраиваем RecyclerView в CardView](http://habrahabr.ru/post/255397/)
* [SwipeRefreshLayout: не сферический и не в вакууме](http://habrahabr.ru/post/256947/)
* [О RecyclerView и выделении элементов](http://habrahabr.ru/post/258195/)
* [Кастомный LayoutManager](http://habrahabr.ru/company/eastbanctech/blog/267497/)
* [Очень удобный абстрактный адаптер для RecyclerView своими руками](http://habrahabr.ru/post/269057/)

**Page navigation**
* [recyclerview headerfooter issue](https://github.com/ArtemMikhaylov/my/wiki/RecyclerView,-CardView#recyclerview-headerfooter-issue)
* [CardView](https://github.com/ArtemMikhaylov/my/wiki/RecyclerView,-CardView#cardview)
* [SwipeRefreshLayout](https://github.com/ArtemMikhaylov/my/wiki/RecyclerView,-CardView,-SwipeRefreshLayout#swiperefreshlayout)

### RecyclerView

Gradle dependencies
```groovy
compile 'com.android.support:recyclerview-v7:+'
```
xml /там ProgressBar, тк не получается вызвать refresh анимацию для нового SwipeRefreshLayout'a програмно.
Полная реализация в проекте UNFO
```xml
<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_height="match_parent"
    android:layout_width="match_parent">

<android.support.v4.widget.SwipeRefreshLayout
    android:id="@+id/swipe_container"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/main_background">

    <!-- A RecyclerView with some commonly used attributes -->
    <android.support.v7.widget.RecyclerView
        android:id="@+id/eventsRecView"
        android:scrollbars="vertical"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>

</android.support.v4.widget.SwipeRefreshLayout>

    <ProgressBar
        android:indeterminateDrawable="@drawable/blue_progress"
        android:layout_height="50dp"
        android:layout_width="50dp" android:layout_gravity="center" android:id="@+id/blue_progress"
        android:visibility="invisible">
    </ProgressBar>

</FrameLayout>
```

RecyclerView.Adapter
```java
public class EventsAdapter extends RecyclerView.Adapter<EventItem> {
    private EventItem.OnItemClickListener listener;
    private ArrayList<Event> events;

    public EventsAdapter(ArrayList<Event> events, EventItem.OnItemClickListener listener) {
        this.listener = listener;
        this.events = events;
    }

    public void setData(ArrayList<Event> events) {
        this.events = events;
        notifyDataSetChanged();
    }

    @Override
    public EventItem onCreateViewHolder(ViewGroup parent, int i) {
        LinearLayout layout = (LinearLayout) LayoutInflater.from(parent.getContext())
                .inflate(R.layout.event_item, parent, false);
        EventItem eventItem = new EventItem(layout, listener);
        return eventItem;
    }

    @Override
    public void onBindViewHolder(EventItem eventItem, int position) {
        eventItem.setData(events.get(position));
    }

    @Override
    public int getItemCount() {
        return events.size();
    }
}
```
RecyclerView.ViewHolder
```java
public class EventItem extends RecyclerView.ViewHolder{
    private Event event;
    private OnItemClickListener listener;
    private TextView tvActionName, tvLocation, tvDates;
    private ImageView ivLock;

    public EventItem(LinearLayout itemView, final OnItemClickListener listener) {
        super(itemView);
        this.listener = listener;
        initUI();
        setListeners();
    }

    private void initUI() {
        tvActionName = (TextView) itemView.findViewById(R.id.tvActionName);
        ...
    }

    private void setListeners() {
        ...
    }

    public void setData(Event event) {
        this.event = event;
        tvActionName.setText(event.getName());
        ...
    }
    ...
    public interface OnItemClickListener {
        public void onItemClick(Event event);
    }
}
```
Fragment/Activity
```java
public class EventsFragment extends BaseFragment implements EventItem.OnItemClickListener, ... {
    private RecyclerView eventsRecyclerV;
    private RecyclerView.LayoutManager layoutManager;
    private EventsAdapter adapter;
    private ArrayList<Event> events;
    ...

    private void initUI() {
        ...
        eventsRecyclerV = (RecyclerView) getView().findViewById(R.id.eventsRecView);
        layoutManager = new LinearLayoutManager(getActivity());  
//layoutManager = new GridLayoutManager(getActivity(), 3);  //3 - count of columns
        eventsRecyclerV.setLayoutManager(layoutManager);
        ...
    }
    ...
    private void showEvents() {
        if(adapter == null) {
            adapter = new EventsAdapter(events, this);
            eventsRecyclerV.setAdapter(adapter);
        } else {
            adapter.setData(events);
        }
    }

    @Override
    public void onItemClick(Event event) {
        Intent intent = new Intent(mActivity, DetailEvent.class);
        intent.putExtra(KEY_EVENT, event);
        startActivityForResult(intent, EVENT_DETAIL);
    }
...
}
```

### RecyclerView header/footer issue

* [StackOverFlow: Is there an addHeaderView equivalent for RecyclerView?](http://stackoverflow.com/questions/26530685/is-there-an-addheaderview-equivalent-for-recyclerview)
* [GitHub mheras / HeaderFooterRecyclerViewAdapter.java](https://gist.github.com/mheras/0908873267def75dc746)
* https://github.com/Karumi/HeaderRecyclerView
* https://github.com/truizlop/SectionedRecyclerView
* https://github.com/levelup/Expandable-RecyclerView

### RecyclerView load more
* http://stackoverflow.com/questions/26543131/how-to-implement-endless-list-with-recyclerview
* http://android-pratap.blogspot.ru/2015/06/endless-recyclerview-with-progress-bar.html
* http://stackoverflow.com/questions/30681905/adding-items-to-endless-scroll-recyclerview-with-progressbar-at-bottom
* https://gist.github.com/ssinss/e06f12ef66c51252563e

### CardView
CardView extends the FrameLayout class 
```groovy
compile 'com.android.support:cardview-v7:21.0.+'
```

### SwipeRefreshLayout
Start refreshing onCreate/onStart Activity
```java
    private void startRefreshAnimation() {
        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                if( /* check if process works */) swipeLayout.setRefreshing(true);
            }
        }, 300);
    }
```
https://stackoverflow.com/questions/26858692/swiperefreshlayout-setrefreshing-not-showing-indicator-initially/35226495#35226495

