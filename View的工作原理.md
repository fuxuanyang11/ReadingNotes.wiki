## ViewRoot 与 DecorView

- View的绘制流程由performTraversals开始，通过measure, layout, draw三个过程将View绘制出来

![performTraversals工作流程图](https://raw.githubusercontent.com/fuxuanyang11/ReadingNotes/master/app/src/main/res/drawable/performTraversals.jpg)

1. measure过程决定View的宽高,通过getMeasureWidth 和 getMeasureHeight 获取宽高。
2. layout过程决定View的坐标,通过getTop, getBottom, getLeft, getRight获取顶点坐标，
并通过getWidth和getHeight方法获取最终宽高
3. Draw过程决定View的显示。

## measure过程
### MeasureSpec
- MeasureSpec通过将SpecMode和SpecSize打包成一个int值。

#### SpecMode有三类
- UNSPECIFIED:父容器不对View有任何限制，要多大给多大，这种情况一般用于系统内部，表示一种测量的状态
- EXACTLY:父容器已经检测出View所需的精确大小，这个时候View的最终大小就是SpecSize所判定的值。
            对应match_parent和具体的数值
- AT_MOST:父容器指定了一个可用大小即SpecSize，View的大小不能大于这个值。对应wrap_content.
![MeasureSpec创建规则](https://raw.githubusercontent.com/fuxuanyang11/ReadingNotes/master/app/src/main/res/drawable/MeasureSpec.jpg)

##### View的Measure过程
- 继承View的自定义控件需要重写onMeasure方法并设置wrap_content时的自身大小，否则在布局中使用wrap_content
相当于使用match_content.
###### 解决该问题：
```
mWidth, mHeight为指定默认宽高
protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        super.onMeasure(widthMeasureSpec, heightMeasureSpec);

        int widthSpecMode = MeasureSpec.getMode(widthMeasureSpec);
        int widthSpecSize = MeasureSpec.getSize(widthMeasureSpec);
        int heightSpecMode = MeasureSpec.getMode(heightMeasureSpec);
        int heightSpecSize = MeasureSpec.getSize(heightMeasureSpec);

        if (widthSpecMode == MeasureSpec.AT_MOST && heightSpecMode == MeasureSpec.AT_MOST) {
            setMeasuredDimension(mWidth, mHeight);
        } else if (widthSpecMode == MeasureSpec.AT_MOST) {
            setMeasuredDimension(mWidth, heightSpecSize);
        } else if (heightSpecMode == MeasureSpec.AT_MOST) {
            setMeasuredDimension(widthSpecSize. mHeight);
        }
    }
```
##### ViewGroup的Measure过程
- 遍历所有子元素的measure方法，ViewGroup是抽象类。需要在measureChildren方法中
测量子元素。


### 在Activity获取View宽高的方法
1. 重写onWindowsFocusChanged
```
@Override
    public void onWindowFocusChanged(boolean hasFocus) {
        super.onWindowFocusChanged(hasFocus);
        if (hasFocus) {
            int width = view.getMeasuredWidth();
            int height = view.getMeasuredHeight();
        }
    }
```

2. view.post(runnable)
```
@Override
    protected void onStart() {
        super.onStart();
        view.post(new Runnable() {
            @Override
            public void run() {
               int width = view.getMeasuredWidth();
               int height = view.getMeasuredHeight();
            }
        });
    }
```

3. ViewTreeObserver
```
@Override
    protected void onStart() {
        super.onStart();
        ViewTreeObserver observer = view.getViewTreeObserver();
        observer.addOnGlobalLayoutListener(new ViewTreeObserver.OnGlobalLayoutListener() {
            @RequiresApi(api = Build.VERSION_CODES.JELLY_BEAN)
            @Override
            public void onGlobalLayout() {
                view.getViewTreeObserver().removeOnGlobalLayoutListener(this);
                int width = view.getMeasuredWidth();
                int height = view.getMeasuredHeight();
            }
        });
    }
```

4. view.measure(int widthMeasureSpec, int heightMeasureSpec)
- 较复杂，暂不考虑

## layout过程
- 最终确定view的宽高，layout过程在measure过程之后，可以认为layout过程的宽高等于
measure过程的宽高，但是如果重写layout方法可使两者不等。

## draw过程
1. 绘制背景background.draw(canvas)
2. 绘制自己(onDraw)
3. 绘制children(dispatchDraw)
4. 绘制装饰(onDrawScrollBars)

- View有一个特殊的方法setWillNotDraw，View默认不开启该标志位，ViewGroup开启，当自定义一个ViewGroup
如无绘制过程，可关闭该标志位，系统会对齐进行优化。反之开启。

