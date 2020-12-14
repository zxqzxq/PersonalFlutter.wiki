初始化阶段，包括两个生命周期函数 createState 和 initState；

组件创建阶段，也可以称组件出生阶段，包括 didChangeDependencies 和 build；

触发组件多次 build ，这个阶段有可能是因为 didChangeDependencies、setState 或者 didUpdateWidget 而引发的组件重新 build ，在组件运行过程中会多次被触发，这也是优化过程中需要着重需要注意的点；

最后是组件销毁阶段，deactivate 和 dispose。* 