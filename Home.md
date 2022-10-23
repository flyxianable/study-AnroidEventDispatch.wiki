# Welcome to the EventDispatchDemo wiki!

## 参考一 ：https://www.jianshu.com/p/a1ff7f15c137

### 1、Activity的窗体关系

![Activity的窗体关系](https://github.com/flyxianable/EventDispatchDemo/blob/main/event1.jpg)

### 2、View树的视图结构

![View树的视图结构](https://github.com/flyxianable/EventDispatchDemo/blob/main/event2.jpg)

### 3、事件分发过程

![事件分发过程](https://github.com/flyxianable/EventDispatchDemo/blob/main/event3.jpg)


## 参考二：

### 一、Activity


1、图解

![activity事件分发](https://github.com/flyxianable/EventDispatchDemo/blob/main/activity%E4%BA%8B%E4%BB%B6%E5%88%86%E5%8F%91.webp)

2、Activity dispatchTouchEvent源码：


   public boolean dispatchTouchEvent(MotionEvent ev) {

        if (ev.getAction() == MotionEvent.ACTION_DOWN) {
            onUserInteraction();
        }
        if (getWindow().superDispatchTouchEvent(ev)) {
            return true;
        }
        return onTouchEvent(ev);
    }

### 二、ViewGroup

**1、图解**

![ViewGroup事件分发](https://github.com/flyxianable/EventDispatchDemo/blob/dev/ViewGoup%E4%BA%8B%E4%BB%B6%E5%88%86%E5%8F%91_%E6%A0%87%E6%B3%A8.png)
后面源码可以按照标注对应着看

2、ViewGroup onInterceptTouchEvent源码

    public boolean onInterceptTouchEvent(MotionEvent ev) {
        if (ev.isFromSource(InputDevice.SOURCE_MOUSE)
                && ev.getAction() == MotionEvent.ACTION_DOWN
                && ev.isButtonPressed(MotionEvent.BUTTON_PRIMARY)
                && isOnScrollbarThumb(ev.getX(), ev.getY())) {
            return true;
        }
        return false;
    }


**2、ViewGroup dispatchTouchEvent源码 （1）**


    public boolean dispatchTouchEvent(MotionEvent ev) {
        ...

        //（2）
        //见View的onFilterTouchEventForSecurity方法
       //Filter the touch event to apply security policies.
      //Params:  event – The motion event to be filtered.
      //Returns:  True if the event should be dispatched, false if the event should be dropped.
       if (onFilterTouchEventForSecurity(ev)) {

         final int action = ev.getAction();
            final int actionMasked = action & MotionEvent.ACTION_MASK;

            // Handle an initial down.
            if (actionMasked == MotionEvent.ACTION_DOWN) {
                // Throw away all previous state when starting a new touch gesture.
                // The framework may have dropped the up or cancel event for the previous gesture
                // due to an app switch, ANR, or some other state change.
                cancelAndClearTouchTargets(ev);
                resetTouchState();
            }

            // Check for interception.
            final boolean intercepted;
            if (actionMasked == MotionEvent.ACTION_DOWN
                    || mFirstTouchTarget != null) {
                final boolean disallowIntercept = (mGroupFlags & FLAG_DISALLOW_INTERCEPT) != 0;
                if (!disallowIntercept) {

                    //（3）
                    //ViewGrou的方法，见后面的源码，官方有4大段的英文注释。
                    intercepted = onInterceptTouchEvent(ev);

                    ev.setAction(action); // restore action in case it was changed
                } else {
                    intercepted = false;
                }
            } else {
                // There are no touch targets and this action is not an initial down
                // so this view group continues to intercept touches.
                intercepted = true;
            }
            if (intercepted || mFirstTouchTarget != null) {
                ev.setTargetAccessibilityFocus(false);
            }

            ...

         if (!canceled && !intercepted) {
           ...
          }

           if (mFirstTouchTarget == null) {
                // No touch targets so treat this as an ordinary view.
                handled = dispatchTransformedTouchEvent(ev, canceled, null,
                        TouchTarget.ALL_POINTER_IDS);
            } else {
               ...
            }

            if (canceled
                    || actionMasked == MotionEvent.ACTION_UP
                    || actionMasked == MotionEvent.ACTION_HOVER_MOVE) {
                resetTouchState();
            } else if (split && actionMasked == MotionEvent.ACTION_POINTER_UP) {
                final int actionIndex = ev.getActionIndex();
                final int idBitsToRemove = 1 << ev.getPointerId(actionIndex);
                removePointersFromTouchTargets(idBitsToRemove);
            }
        }

        if (!handled && mInputEventConsistencyVerifier != null) {
            mInputEventConsistencyVerifier.onUnhandledEvent(ev, 1);
        }
        
       return handled;

}
   

