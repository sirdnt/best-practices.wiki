### Make RecyclerViewAdaper implement Filterable
```java
public class EntitiesAdapter extends RecyclerView.Adapter<EntitiesAdapter.EntityViewHolder> implements Filterable
    private List<Entity> mOriginalList;
    private List<Entity> mFilteredList;
...
    @Override
    public Filter getFilter() {
        return new Filter() {
            @Override
            protected FilterResults performFiltering(CharSequence charSequence) {
                String filterString = charSequence.toString();
                List<Entity> entities = new ArrayList<>();
                if (filterString.isEmpty()) {
                    entities = mOriginalList;
                } else {
                    for (Entity entity : mOriginalList) {
                        if (entity.getName().toLowerCase().contains(filterString.toLowerCase())) {
                            entities.add(entity);
                        }
                    }
                }

                FilterResults filterResults = new FilterResults();
                filterResults.values = entities;
                return filterResults;
            }

            @Override
            protected void publishResults(CharSequence charSequence, FilterResults filterResults) {
                mFilteredList = (List<Entity>) filterResults.values;
                notifyDataSetChanged();
            }
        };
    }
```
### UI Search
Create menu xml file  
res>menu>menu.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <item
        android:id="@+id/action_search"
        android:icon="@drawable/ic_search_white_24dp"
        android:title="@string/menu_search"
        android:orderInCategory="99"
        app:showAsAction="always"
        app:actionViewClass="android.support.v7.widget.SearchView" />

</menu>
```
Create searchable xml
res > xml > searchable.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<searchable xmlns:android="http://schemas.android.com/apk/res/android"
    android:hint="@string/search_hint"
    android:label="@string/app_name" />
```
Define meta data on manifest
```xml
...
<activity android:name=".FilterActivity">
    <meta-data
        android:name="android.app.searchable"
        android:resource="@xml/searchable" />
</activity>
...
```
### Handle event search
```java
...
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.activity_filter_menu, menu);

        SearchManager searchManager = (SearchManager) getSystemService(Context.SEARCH_SERVICE);
        SearchView searchView = (SearchView) menu.findItem(R.id.action_search).getActionView();
        searchView.setSearchableInfo(searchManager.getSearchableInfo(getComponentName()));
        searchView.setMaxWidth(Integer.MAX_VALUE);

        searchView.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
            @Override
            public boolean onQueryTextSubmit(String query) {
                mEntitiesAdapter.getFilter().filter(query);
                return false;
            }

            @Override
            public boolean onQueryTextChange(String query) {
                mEntitiesAdapter.getFilter().filter(query);
                return false;
            }
        });
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        int id = item.getItemId();
        if (id == R.id.action_search) {
            return true;
        }
        return super.onOptionsItemSelected(item);
    }
```
