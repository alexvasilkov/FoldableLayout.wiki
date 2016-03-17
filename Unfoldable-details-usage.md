1. Create layout for your activity as following:

    ```
    <FrameLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <com.alexvasilkov.foldablelayout.sample.views.OrientationRecyclerView
            android:id="@+id/recycler_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:cacheColorHint="@android:color/transparent"
            android:clipToPadding="false"
            android:fadeScrollbars="true"
            android:padding="@dimen/item_margin"
            android:scrollbarStyle="outsideOverlay"/>

        <View
            android:id="@+id/touch_interceptor_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>

        <LinearLayout
            android:id="@+id/details_layout"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:background="#333"
            android:orientation="vertical">

            ...

        </LinearLayout>

        <com.alexvasilkov.foldablelayout.UnfoldableView
            android:id="@+id/unfoldable_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>

    </FrameLayout>
    ```

    If you want to have horizontal functionality as well add separate `landscape` XML layout file and define `UnfoldableView` as below.
        
    ```
    <com.alexvasilkov.foldablelayout.UnfoldableView
        android:id="@+id/unfoldable_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:fll_orientation="horizontal"/>
    ```
    
    Also, remember to set horizontal `LayoutManager` your `RecyclerView`. You can see how it is done automatically with `OrientationRecyclerView` in the sample app.

2. Initialize layout:

    ```
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(...);

        RecyclerView recyclerView = Views.find(this, R.id.recycler_view);
        PaintingsRecyclerAdapter paintingAdapter = new PaintingsRecyclerAdapter(this);
        paintingAdapter.setPaintingClickListener(this);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));
        recyclerView.addItemDecoration(new MarginDecoration(this));
        recyclerView.setAdapter(paintingAdapter);

        mListTouchInterceptor = findViewById(R.id.touch_interceptor_view);
        mListTouchInterceptor.setClickable(false);

        mDetailsLayout = findViewById(R.id.details_layout);
        mDetailsLayout.setVisibility(View.INVISIBLE);

        mUnfoldableView = (UnfoldableView) findViewById(R.id.unfoldable_view);

        mUnfoldableView.setOnFoldingListener(new UnfoldableView.SimpleFoldingListener() {
            @Override
            public void onUnfolding(UnfoldableView unfoldableView) {
                mListTouchInterceptor.setClickable(true);
                mDetailsLayout.setVisibility(View.VISIBLE);
            }

            @Override
            public void onUnfolded(UnfoldableView unfoldableView) {
                mListTouchInterceptor.setClickable(false);
            }

            @Override
            public void onFoldingBack(UnfoldableView unfoldableView) {
                mListTouchInterceptor.setClickable(true);
            }

            @Override
            public void onFoldedBack(UnfoldableView unfoldableView) {
                mListTouchInterceptor.setClickable(false);
                mDetailsLayout.setVisibility(View.INVISIBLE);
            }
        });
    }
    ```

    (Touch interceptor view is used to temporary disable list view scrolling)

3. Add back button handler:

    ```
    @Override
    public void onBackPressed() {
        if (mUnfoldableView != null && (mUnfoldableView.isUnfolded() || mUnfoldableView.isUnfolding())) {
            mUnfoldableView.foldBack();
        } else {
            super.onBackPressed();
        }
    }
    ```

4. When user selects item in the list you should initialize details view with corresponding data.
After that you can start unfolding details with:

    ```
    mUnfoldableView.unfold(coverView, mDetailsLayout);
    ```

    Where `coverView` is a view from the list that will be animated.  
    Note, that it **must not** be a list item's root layout, since `UnfoldableView` will try to remove it
    from it's parent, and `ListView` and `RecyclerView` will not behave correctly in this case.

5. If your list adapter may be invalidated during details unfolding, you should ensure `UnfoldableView` is still using correct `coverView`. That mean you should find correct `coverView` (scrolling to it if necessary) and update `UnfoldableView` using:

    ```
    mUnfoldableView.changeCoverView(coverView);
    ```
