### Fold shading ###

You can implement custom fold shading using `FoldShading` interface, or you can use `SimpleFoldShading` (used by default) or `GlanceFoldShading` implementations.

`GlanceFoldShading` usage example:

```
Bitmap glance = ((BitmapDrawable) getResources().getDrawable(R.drawable.unfold_glance)).getBitmap();
mUnfoldableView.setFoldShading(new GlanceFoldShading(this, glance));
```

Note that `setFoldShading()` method should be called before `setAdapter()`.

### Changing cover view during unfolding ###

If your list adapter may be invalidated during details unfolding, you should ensure `UnfoldableView` is still using correct `coverView`. That mean you should find correct `coverView` (scrolling to it if necessary) and update `UnfoldableView` using:

```
mUnfoldableView.changeCoverView(coverView);
```

