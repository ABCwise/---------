<template>
    <div>
        <h1>{{ title }}</h1>
    <span >{{ rating }}</span>
   <button @click="fun">点击收藏</button>
   </div> 
   <p>创建分支后修改代码</p>
</template>
<script>
export default {
    name:"Movie",
    props:["title","rating"],
    data:function(){
        return{
        }

    },
      created:function(){
    console.log("Movie组件创建")
  },
    methods:{
        fun(){
            alert("收藏成功")
        }
    }
}
</script>
