Welcome to the learnreact wiki!

这里是一些简单的笔记：

react fiber：react16.0之后的框架，对react的底层算法改良

react面向数据编程


入口文件：index.js

什么是组件：网页上的一部分，在react中，以大写字母开头的内容都是组件
**组件必须以大写字母开头。**


react里尽量不要操作dom，去操作数据即可

jsx语法：

1.{}里写js表达式 jsx里只能写表达式
2.Render返回的只能是一个jsx，即一级主标签只能有一个
<button onclick={this.handleBtnClick}>add</button>
3.因为js表达式只能在{}里写，所以把函数名括起来了，this指向这个组件
4.State是组件里数据存放的位置
5.在react里添加数据要用this.setState函数，直接添加不可以
6.数据state发生变化，会重新render


父子组件的通信：
父向子：1. 父组件通过属性的形式给子组件传值
2.子组件通过this.props去使用父组件传过来的值

子向父：1. 子组件通过调用父组件传过来的方法给父组件传值，参数即可
例子：
父组件里：
子组件的写法
<TodoItem delete={this.handleDelete.bind(this)} content={item} index={index}/>
方法：
handleDelete(index) {
    const list = [...this.state.list];
    list.splice(index, 1);
    this.setState({
        list : list,
    })
}



子组件里：
自己：
<div onClick={this.handleDetele.bind(this)}>{this.props.content}</div>
方法：
handleDetele(index) {
    this.props.delete(this.props.index);
}


行内样式书写：第一层{}表示js表达式，第二层{}表示是个对象，
<button style={{background : 'blue', color : 'red'}} onClick={this.handleBtnClick.bind(this)}>add</button>


解决render返回的只有一层标签，但是不想要外层包裹的dom：
可以把最外层标签替换成：<React.Fragment></React.Fragment>
这样就不会渲染最外层标签

