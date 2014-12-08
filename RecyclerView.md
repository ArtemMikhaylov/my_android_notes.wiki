* [Внедряем материальный дизайн](http://habrahabr.ru/company/surfingbird/blog/244387/)
* [**Creating Lists and Cards**](http://developer.android.com/training/material/lists-cards.html)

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
        tvLocation = (TextView) itemView.findViewById(R.id.tvLocation);
        tvDates = (TextView) itemView.findViewById(R.id.tvDates);
        ivLock = (ImageView) itemView.findViewById(R.id.ivLock);
    }

    private void setListeners() {
        itemView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if(listener != null)
                    listener.onItemClick(event);
            }
        });
    }

    public void setData(Event event) {
        this.event = event;
        tvActionName.setText(event.getName());
        if(event.getLocationCity() != null && !TextUtils.isEmpty(event.getLocationCity()))
            tvLocation.setText(event.getLocationCity());
        tvDates.setText(DateHelper.getEventDates(event));
        setVisabilityForLockImage();
    }

    private void setVisabilityForLockImage() {
        if(event.isPrivate())
            ivLock.setVisibility(View.VISIBLE);
        else
            ivLock.setVisibility(View.INVISIBLE);
    }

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