### 自定义View的分类

- 继承View重写onDraw:需重写onDraw方法，并需要自己支持wrap_content,padding也需处理、
- 继承ViewGroup派生特殊的layout:需处理ViewGroup的测量、布局两个过程，还需要处理
子元素的测量布局过程
- 继承特定的View：容易实现。无需处理wrap_content, padding
- 继承特定的ViewGroup：无需处理ViewGroup的测量、布局两个过程

### 自定义View注意事项
1. 让View支持wrap_content
2. 如有必要，让View支持padding
3. 尽量不要在View中使用Handler，View本身就提供了post方法。
4. View中如果有线程或者动画，需要及时停止，在View#onDetachedFromWindow方法中处理
5. View带有滑动嵌套情形时，需要处理好滑动冲突。
