#### GenericViewTransformer

This is a BaseViewTransformer that insets the content view slightly behind the bottom sheet as it's open.

[GIF](http://i.imgur.com/0u77ydX.gif)

```java
public class GenericViewTransformer extends BaseViewTransformer {
    @Override
    public void transformView(float translation, float maxTranslation, float peekedTranslation, BottomSheetLayout parent, View view) {
        float progress = Math.min(translation / peekedTranslation, 1);
        float scale = (1 - progress) + progress * 0.9f;
        view.setScaleX(scale);
        view.setScaleY(scale);

        if (translation == 0 || translation == parent.getHeight()) {
            parent.setBackgroundColor(0);
            ensureLayer(view, View.LAYER_TYPE_NONE);
        } else {
            parent.setBackgroundColor(view.getResources().getColor(<whatever you want>));
            ensureLayer(view, View.LAYER_TYPE_HARDWARE);
        }

        float translationToTop = -(view.getHeight() * (1 - scale)) / 2;
        view.setTranslationY(translationToTop + progress * 20 * view.getContext().getResources().getDisplayMetrics().density);
    }

    private void ensureLayer(View view, int layerType) {
        if (view.getLayerType() != layerType) {
            view.setLayerType(layerType, null);
        }
    }
}
```

#### Handling backpress

Our convention at Flipboard is to handle interaction between the bottomsheet and back button presses via `onBackPressed()` in a base activity. You can see this as well in the sample app.

```java
public class BaseActivity extends AppCompatActivity {

    protected BottomSheetLayout bottomSheetLayout;

    @Override
    public void onBackPressed() {
        if (bottomSheetLayout.isSheetShowing()) {
            if (bottomSheetLayout.getState() == BottomSheetLayout.State.EXPANDED) {
                bottomSheetLayout.peekSheet();
            } else {
                bottomSheetLayout.dismissSheet();
            }
        } else {
            super.onBackPressed();
        }
    }
}
```