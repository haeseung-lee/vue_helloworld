<template>
  <div id="app">
    <h1>내 할 일 목록</h1>

    <!-- 입력 박스 & 추가 버튼 -->
    <input v-model="newTodo" @keyup.enter="addTodo" placeholder="할 일을 입력하세요."/>
    <button @click="addTodo">추가</button>

    <!-- 할 일 리스트 -->
    <ul>
      <li v-for="(todo, index) in todos" :key="index" :class="{ done:todo.done }">
        <input type="checkbox" v-model="todo.done"/>
        <span>{{ todo.text }}</span>
        <button @click="removeTodo(index)">삭제</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data(){
    return{
      newTodo: '', //새 할 일 입력값
      todos:[  //할 일 목록
        {text: '제미나이 프롬프팅', done: false},
        {text: '유튜브 인코딩 깨지는거 이스케이프 처리', done: false},
        {text: 'api 연동 실패 시 후처리 확인', done: false}
      ],
    };
  },
  methods:{
    addTodo(){
      if(!this.newTodo.trim()) return;
      this.todos.push({text: this.newTodo.trim(), done: false});
      this.newTodo = '';
    },
    removeTodo(index){
      this.todos.splice(index, 1);
    }
  }
}
</script>
<style scoped>
#app {
  max-width: 400px;
  margin: 40px auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  text-align: center;
  color: #42b983;
}

input[type="text"], button {
  padding: 8px;
  font-size: 16px;
}

input[type="text"] {
  width: 70%;
  margin-right: 10px;
}

button {
  background-color: #42b983;
  border: none;
  color: white;
  cursor: pointer;
}

button:hover {
  background-color: #369870;
}

ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

li {
  display: flex;
  align-items: center;
  margin-bottom: 8px;
}

li.done span {
  text-decoration: line-through;
  color: gray;
}

li button {
  margin-left: auto;
  background-color: #ff4d4d;
}

li button:hover {
  background-color: #cc0000;
}
</style>