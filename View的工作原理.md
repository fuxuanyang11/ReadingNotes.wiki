### ViewRoot 与 DecorView

- View的绘制流程由performTraversals开始，通过measure, layout, draw三个过程将View绘制出来

[performTraversals工作流程图](https://raw.githubusercontent.com/fuxuanyang11/ReadingNotes/master/app/src/main/res/drawable/performTraversals.jpg)

1. measure过程决定View的宽高,通过getMeasureWidth 和 getMeasureHeight 获取宽高。
2. layout过程决定View的坐标,通过getTop, getBottom, getLeft, getRight获取顶点坐标，
并通过getWidth和getHeight方法获取最终宽高
3. Draw过程决定View的显示。