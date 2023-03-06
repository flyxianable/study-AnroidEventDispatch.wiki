# Welcome to the EventDispatchDemo wiki!

## 参考一 ：https://www.jianshu.com/p/a1ff7f15c137

           https://www.jianshu.com/p/38015afcdb58

### 1、Activity的窗体关系

![Activity的窗体关系](https://github.com/flyxianable/EventDispatchDemo/blob/main/event1.jpg)

### 2、View树的视图结构

![View树的视图结构](https://github.com/flyxianable/EventDispatchDemo/blob/main/event2.jpg)

### 3、事件分发过程

    1. 所有的dispatchTouchEvent当为true的时候则直接消费（），为false的时候则传递给上一层的onTouchEvent方法，Activity例外false它也会消费掉，

    当为super方法的时候则向下一层的dispatchTouchEvent传递，注意：ViewGroup由于有onInterceptTouchEvent，

   他会先传递到onInterceptTouchEvent！！！

    （return super.dispatchTouchEvent(ev) 才是往下走，返回true 或者 false 事件就被消费了）

    2.onInterceptTouchEvent（ViewGroup特有）为super/false时候可以向下一层传递到dispatchTouchEvent，当为true的时候，则表示要自己消化，
    则会传递到自身的onTouchEvent方法。

    3.所有的onTouchEvent方法，当返回为true的时候表示自己要消费（结束），当为super/false的话则传递给上一层的onTouchEvent方法。

![事件分发过程](https://github.com/flyxianable/EventDispatchDemo/blob/main/event3.jpg)

![image](https://user-images.githubusercontent.com/2321886/211971192-f6dfeaa7-67c6-4355-a1e0-cb5729092e29.png)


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


3、View的onFilterTouchEventForSecurity方法


    /**
     * Implement this method to intercept all touch screen motion events.  This
     * allows you to watch events as they are dispatched to your children, and
     * take ownership of the current gesture at any point.
     *
     * <p>Using this function takes some care, as it has a fairly complicated
     * interaction with {@link View#onTouchEvent(MotionEvent)
     * View.onTouchEvent(MotionEvent)}, and using it requires implementing
     * that method as well as this one in the correct way.  Events will be
     * received in the following order:
     *
     * <ol>
     * <li> You will receive the down event here.
     * <li> The down event will be handled either by a child of this view
     * group, or given to your own onTouchEvent() method to handle; this means
     * you should implement onTouchEvent() to return true, so you will
     * continue to see the rest of the gesture (instead of looking for
     * a parent view to handle it).  Also, by returning true from
     * onTouchEvent(), you will not receive any following
     * events in onInterceptTouchEvent() and all touch processing must
     * happen in onTouchEvent() like normal.
     * <li> For as long as you return false from this function, each following
     * event (up to and including the final up) will be delivered first here
     * and then to the target's onTouchEvent().
     * <li> If you return true from here, you will not receive any
     * following events: the target view will receive the same event but
     * with the action {@link MotionEvent#ACTION_CANCEL}, and all further
     * events will be delivered to your onTouchEvent() method and no longer
     * appear here.
     * </ol>
     *
     * @param ev The motion event being dispatched down the hierarchy.
     * @return Return true to steal motion events from the children and have
     * them dispatched to this ViewGroup through onTouchEvent().
     * The current target will receive an ACTION_CANCEL event, and no further
     * messages will be delivered here.
     */

public boolean onInterceptTouchEvent(MotionEvent ev) {

        if (ev.isFromSource(InputDevice.SOURCE_MOUSE)

                && ev.getAction() == MotionEvent.ACTION_DOWN

                && ev.isButtonPressed(MotionEvent.BUTTON_PRIMARY)

                && isOnScrollbarThumb(ev.getX(), ev.getY())) {

            return true;
        }

        return false;

    }





