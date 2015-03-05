**Page navigation**
* [Filtering in adapter by String](https://github.com/ArtemMikhaylov/my/wiki/SerchView,-Filtring#filtering-in-adapter-by-string)
* [Styles for SearchView](https://github.com/ArtemMikhaylov/my/wiki/SerchView,-Filtring#styles-for-searchview)



### Filtering in adapter by String
в адаптере хранятся две коллекции, одна полная, другая отфильтрованая.  Адаптер работает с отфильтрованной. 
Для того, чтобы не хранить 2 коллекции, можно например сделать поле в модели(показывать/не показывать)
```java
ArrayList<Speaker> speakers;
ArrayList<Speaker> filtredSpeakers;
```

**Мой вариант**
```java
public void filter(final CharSequence constraing) {
        new AsyncTask<CharSequence, Void, ArrayList<Speaker>>() {
            @Override
            protected ArrayList<Speaker> doInBackground(CharSequence... charSequences) {
                CharSequence charSequence = charSequences[0].toString().toLowerCase();
                if(charSequence.toString().length() > 0) {
                    ArrayList<Speaker> filtred = new ArrayList<Speaker>();
                    for (Speaker speaker : speakers) {
                        if (speaker.name.toLowerCase().contains(charSequence)
//                            ||speaker.email.toLowerCase().contains(constraint)
//                            ||speaker.company.toLowerCase().contains(constraint)
//                            ||speaker.location.toLowerCase().contains(constraint)
//                            ||speaker.position.toLowerCase().contains(constraint)
                                ) {
                            filtred.add(speaker);
                        }
                    }
                    return filtred;
                } else {
                    return speakers;
                }
            }

            @Override
            protected void onPostExecute(ArrayList<Speaker> speakers) {
                filtredSpeakers = speakers;
                notifyDataSetChanged();
            }
        }.execute(constraing);
    }
```


**Вариант из УНФО**
```java
public Filter getFilter(CharSequence constraint) {
        if (filter == null)
            filter = new SpeakerFilter();
        filter.publishResults(constraint,filter.performFiltering(constraint));
        return filter;
    }


    private class SpeakerFilter extends Filter {
        @Override //async method
        protected FilterResults performFiltering(CharSequence constraint) {
            // NOTE: this function is *always* called from a background thread, and
            // not the UI thread.
            constraint = constraint.toString().toLowerCase();
            FilterResults result = new FilterResults();
            if (constraint != null && constraint.toString().length() > 0) {
                ArrayList<Speaker> founded = new ArrayList<Speaker>();
                for (Speaker speaker : speakers) {
                    if (speaker.name.toLowerCase().contains(constraint)
//                            ||speaker.email.toLowerCase().contains(constraint)
//                            ||speaker.company.toLowerCase().contains(constraint)
//                            ||speaker.location.toLowerCase().contains(constraint)
//                            ||speaker.position.toLowerCase().contains(constraint)
                        )
                        founded.add(speaker);
                }
                result.values = founded;
                result.count = founded.size();
            } else {
                result.values = speakers;
                result.count = speakers.size();
            }
            return result;
        }


        @Override
        protected void publishResults(CharSequence charSequence, FilterResults filterResults) {
            filtredSpeakers.clear();
            for (Speaker o : (List<Speaker>) filterResults.values) {
                filtredSpeakers.add(o);
            }
            notifyDataSetChanged();
        }
    }
```

### Styles for SearchView
Вам не нужно указывать все (или вообще какие-то) из аттрибутов. Значения по-умолчанию должны подойти большинству приложений.
```xml
<style name="Theme.MyTheme" parent="Theme.AppCompat">
    <item name="searchViewStyle">@style/MySearchViewStyle</item>
</style>
<style name="MySearchViewStyle" parent="Widget.AppCompat.SearchView">
    <!-- Background for the search query section (e.g. EditText) -->
    <item name="queryBackground">...</item>
    <!-- Background for the actions section (e.g. voice, submit) -->
    <item name="submitBackground">...</item>
    <!-- Close button icon -->
    <item name="closeIcon">...</item>
    <!-- Search button icon -->
    <item name="searchIcon">...</item>
    <!-- Go/commit button icon -->
    <item name="goIcon">...</item>
    <!-- Voice search button icon -->
    <item name="voiceIcon">...</item>
    <!-- Commit icon shown in the query suggestion row -->
    <item name="commitIcon">...</item>
    <!-- Layout for query suggestion rows -->
    <item name="suggestionRowLayout">...</item>
</style>
```