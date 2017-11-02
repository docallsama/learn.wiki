使用 UICollectionView 控件

在设置 collectionview 的 item count 使用的是，图片数量 * 100

通过对 indexpath 进行取余，可以获取到当前滑动到的图片

自动滚动使用 NSTimer 进行方法调用，在滑动开始时候停止 timer ，在滑动结束以及 scrollview 结束滑动动画的时候重新开启timer

