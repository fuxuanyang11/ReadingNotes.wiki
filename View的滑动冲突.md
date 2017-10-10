### 常见的三种滑动冲突
- 场景1:外部滑动方向和内部滑动方向不一致
- 场景2:外部滑动方向和内部滑动方向一致
- 场景3:上面两种情况的嵌套

### 解决滑动冲突的方法
- 外部拦截法

伪代码如下
```
   public boolean onIntercetTouchEvent(MotionEvent event) {

        boolean interceted = false;

        int x  = (int) event.getX();
        int y  = (int) event.getY();
        switch (event.getAction()) {
            case MotionEvent.ACTION_DOWN:
                interceted = false;
                break;
            case MotionEvent.ACTION_MOVE:
                if (父容器需要当前点击事件) {
                    interceted = true;
                } else {
                    interceted = false;
                }
                break;
            case MotionEvent.ACTION_UP:
                interceted = false;
                break;
            default:
                    break;
        }

        mLastXInterpet = x;
        mLastYInterpet = y;
        return interceted;
    }
```

- 内部拦截法
伪代码如下
```

 public boolean onIntercetTouchEvent(MotionEvent event) {

        int x  = (int) event.getX();
        int y  = (int) event.getY();
        switch (event.getAction()) {
            case MotionEvent.ACTION_DOWN:
                parent.requestDisallowInterceptTouchEvent(true);
                interceted = false;
                break;
            case MotionEvent.ACTION_MOVE:
                int deltaX = x - mLastX;
                int deltaY = y - mLastY;
                if (父容器需要当前点击事件) {
                    parent.requestDisallowInterceptTouchEvent(false);
                }
                break;
            case MotionEvent.ACTION_UP:
                break;
            default:
                    break;
        }

        mLastXInterpet = x;
        mLastYInterpet = y;
        return super.dispatchTouchEvent(event);
    }

并需要对父容器进行修改：
  public boolean onIntercetTouchEvent(MotionEvent event) {
        if (event.getAction() == MotionEvent.ACTION_DOWN) {
          return false;
         } else {
          return true;
         }
    }
```


