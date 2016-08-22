示例demo

js 默认情况下显示tip为success类型

$.bhTip({
    content: '评价成功!',
    onClosed: function(){
        alert("hello~");
    }
});
js 设置state值，显示评价失败提示

$.bhTip({
    content: '评价失败!',
    state: 'danger',
    iconClass: 'icon-close'//如：图标class：icon-check
});