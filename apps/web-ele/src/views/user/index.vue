<!-- <template>
  <div class="space-y-6 p-6">
    <!-- 页面标题和操作栏 -->
    <!-- <div class="flex items-center justify-between">
      <h1 class="text-3xl font-bold text-gray-800 dark:text-white">用户管理</h1>
      <button
        class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition-colors flex items-center space-x-2 shadow-md hover:shadow-lg"
      >
        <span class="text-xl">➕</span>
        <span>新增用户</span>
      </button>
    </div> --> -->

    <!-- 搜索和筛选卡片
    <div class="bg-white dark:bg-gray-800 rounded-lg shadow-md p-6 border border-gray-200 dark:border-gray-700">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
        <input
          v-model="searchQuery"
          type="text"
          class="px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 dark:bg-gray-700 dark:text-white transition-all"
          placeholder="搜索用户名、邮箱..."
        />
        <select
          class="px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 dark:bg-gray-700 dark:text-white transition-all"
        >
          <option value="">全部状态</option>
          <option value="active">活跃</option>
          <option value="inactive">非活跃</option>
          <option value="banned">已禁用</option>
        </select>
        <select
          class="px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 dark:bg-gray-700 dark:text-white transition-all"
        >
          <option value="">全部角色</option>
          <option value="admin">管理员</option>
          <option value="user">普通用户</option>
        </select>
        <button
          class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition-colors shadow-md hover:shadow-lg"
        >
          搜索
        </button>
      </div>
    </div> -->


              <!-- <td class="py-4 px-6">
                <div class="flex items-center space-x-4">
                  <div
                    class="w-12 h-12 rounded-full bg-gradient-to-br from-blue-400 via-purple-500 to-pink-500 flex items-center justify-center text-white font-bold text-lg shadow-lg"
                  >
                    {{ user.name.charAt(0) }}
                  </div>
                  <div>
                    <p class="font-semibold text-gray-800 dark:text-white text-base">
                      {{ user.name }}
                    </p>
                    <p class="text-sm text-gray-500 dark:text-gray-400 mt-1">{{ user.email }}</p>
                  </div>
                </div>
              </td>
              <td class="py-4 px-6">
                <span
                  class="px-4 py-1.5 rounded-full text-xs font-semibold shadow-sm"
                  :class="{
                    'bg-gradient-to-r from-purple-100 to-purple-200 text-purple-800 dark:from-purple-900 dark:to-purple-800 dark:text-purple-200':
                      user.role === '管理员',
                    'bg-gradient-to-r from-blue-100 to-blue-200 text-blue-800 dark:from-blue-900 dark:to-blue-800 dark:text-blue-200':
                      user.role === '普通用户',
                  }"
                >
                  {{ user.role }}
                </span>
              </td>
              <td class="py-4 px-6">
                <span
                  class="px-4 py-1.5 rounded-full text-xs font-semibold shadow-sm"
                  :class="{
                    'bg-gradient-to-r from-green-100 to-green-200 text-green-800 dark:from-green-900 dark:to-green-800 dark:text-green-200':
                      user.status === '活跃',
                    'bg-gradient-to-r from-gray-100 to-gray-200 text-gray-800 dark:from-gray-700 dark:to-gray-600 dark:text-gray-200':
                      user.status === '非活跃',
                    'bg-gradient-to-r from-red-100 to-red-200 text-red-800 dark:from-red-900 dark:to-red-800 dark:text-red-200':
                      user.status === '已禁用',
                  }"
                >
                  {{ user.status }}
                </span>
              </td>
              <td class="py-4 px-6 text-gray-600 dark:text-gray-400 font-medium">
                {{ user.registerTime }}
              </td>
              <td class="py-4 px-6">
                <div class="flex items-center space-x-3">
                  <button
                    class="px-4 py-1.5 text-sm text-blue-600 hover:bg-blue-50 dark:hover:bg-blue-900 rounded-lg transition-all duration-200 font-medium hover:shadow-md"
                  >
                    编辑
                  </button>
                  <button
                    class="px-4 py-1.5 text-sm text-red-600 hover:bg-red-50 dark:hover:bg-red-900 rounded-lg transition-all duration-200 font-medium hover:shadow-md"
                  >
                    删除
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div> -->

      <!-- 分页
      <div
        class="flex items-center justify-between px-6 py-5 border-t border-gray-200 dark:border-gray-700 bg-gray-50 dark:bg-gray-900"
      >
        <div class="text-sm text-gray-600 dark:text-gray-400 font-medium">
          显示 <span class="font-bold text-gray-800 dark:text-white">1-10</span> 条，共
          <span class="font-bold text-gray-800 dark:text-white">{{ users.length }}</span> 条
        </div>
        <div class="flex items-center space-x-2">
          <button
            class="px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700 transition-all duration-200 font-medium shadow-sm hover:shadow-md"
          >
            上一页
          </button>
          <button
            class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition-all duration-200 font-medium shadow-md hover:shadow-lg"
          >
            1
          </button>
          <button
            class="px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700 transition-all duration-200 font-medium shadow-sm hover:shadow-md"
          >
            2
          </button>
          <button
            class="px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700 transition-all duration-200 font-medium shadow-sm hover:shadow-md"
          >
            下一页
          </button>
        </div>
      </div>
    </div>
  </div>
</template> -->

<!-- <script setup lang="ts">
import { ref, computed } from 'vue';

const searchQuery = ref('');

const users = ref([
  {
    id: 1,
    name: '张三',
    email: 'zhangsan@example.com',
    role: '管理员',
    status: '活跃',
    registerTime: '2024-01-15',
  },
  {
    id: 2,
    name: '李四',
    email: 'lisi@example.com',
    role: '普通用户',
    status: '活跃',
    registerTime: '2024-02-20',
  },
  {
    id: 3,
    name: '王五',
    email: 'wangwu@example.com',
    role: '普通用户',
    status: '非活跃',
    registerTime: '2024-03-10',
  },
  {
    id: 4,
    name: '赵六',
    email: 'zhaoliu@example.com',
    role: '普通用户',
    status: '已禁用',
    registerTime: '2024-01-05',
  },
  {
    id: 5,
    name: '钱七',
    email: 'qianqi@example.com',
    role: '管理员',
    status: '活跃',
    registerTime: '2024-02-28',
  },
]);

const filteredUsers = computed(() => {
  if (!searchQuery.value) {
    return users.value;
  }
  const query = searchQuery.value.toLowerCase();
  return users.value.filter(
    (user) =>
      user.name.toLowerCase().includes(query) || user.email.toLowerCase().includes(query)
  );
});
</script>

<style scoped>
/* 使用 WindiCSS/TailwindCSS 的动画和过渡效果 */
</style> -->

<template>
  <div class="min-h-screen bg-gray-100">
    <!-- 顶部导航栏 -->
    <header class="bg-blue-600 text-white p-4">
      <h1 class="text-xl">用户管理系统</h1>
    </header>

    <div class="p-8">
      <!-- 添加用户按钮 -->
      <div class="mb-4">
        <button @click="addUser" class="bg-blue-500 text-white px-4 py-2 rounded-lg hover:bg-blue-600 transition duration-200">添加用户</button>
      </div>

      <!-- 用户列表 -->
<div class="bg-white shadow-md rounded-lg p-6">
  <h2 class="text-lg font-semibold mb-4 text-black">用户列表</h2>
  <table class="min-w-full table-auto border-collapse">
    <thead>
      <tr>
        <th class="border-b p-2 text-left text-black">ID</th>
        <th class="border-b p-2 text-left text-black">用户名</th>
        <th class="border-b p-2 text-left text-black">邮箱</th>
        <th class="border-b p-2 text-left text-black">操作</th>
      </tr>
    </thead>
          <tbody>
            <tr v-for="user in users" :key="user.id">
              <td class="border-b p-2 text-black">{{ user.id }}</td>
              <td class="border-b p-2 text-black">{{ user.name }}</td>
              <td class="border-b p-2 text-black">{{ user.email }}</td>
              <td class="border-b p-2 text-black">
                <button @click="editUser(user)" class="bg-yellow-500 text-white px-3 py-1 rounded-md hover:bg-yellow-600 transition duration-200">编辑</button>
                <button @click="deleteUser(user.id)" class="bg-red-500 text-white px-3 py-1 rounded-md hover:bg-red-600 transition duration-200 ml-2">删除</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 添加/编辑用户模态框 -->
    <div v-if="showModal" class="fixed inset-0 bg-gray-600 bg-opacity-50 flex justify-center items-center">
      <div class="bg-white p-6 rounded-lg shadow-lg w-1/3">
        <h2 class="text-lg font-semibold mb-4">{{ isEditMode ? '编辑用户' : '添加新用户' }}</h2>
        <div class="mb-4">
          <label class="block text-gray-700 mb-2">用户名</label>
          <input v-model="currentUser.name" type="text" class="w-full p-2 border border-gray-300 rounded-md" placeholder="请输入用户名" />
        </div>
        <div class="mb-4">
          <label class="block text-gray-700 mb-2">邮箱</label>
          <input v-model="currentUser.email" type="email" class="w-full p-2 border border-gray-300 rounded-md" placeholder="请输入邮箱" />
        </div>
        <div class="flex justify-end">
          <button @click="saveUser" class="bg-blue-500 text-white px-4 py-2 rounded-lg hover:bg-blue-600 transition duration-200 mr-2">{{ isEditMode ? '保存' : '提交' }}</button>
          <button @click="closeModal" class="bg-gray-500 text-white px-4 py-2 rounded-lg hover:bg-gray-600 transition duration-200">取消</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showModal: false,          // 控制模态框显示
      isEditMode: false,         // 是否处于编辑模式
      currentUser: {             // 当前操作的用户数据
        id: null,
        name: '',
        email: ''
      },
      users: [                   // 用户列表
        { id: 1, name: '张三', email: 'zhangsan@example.com' },
        { id: 2, name: '李四', email: 'lisi@example.com' },
        { id: 3, name: '王五', email: 'wangwu@example.com' }
      ]
    };
  },
  methods: {
    // 打开添加用户模态框
    addUser() {
      this.isEditMode = false;  // 设置为添加模式
      this.currentUser = { id: null, name: '', email: '' };  // 清空当前用户数据
      this.showModal = true;  // 显示模态框
    },
    // 打开编辑用户模态框
    editUser(user) {
      this.isEditMode = true;  // 设置为编辑模式
      this.currentUser = { ...user };  // 将用户信息填入表单
      this.showModal = true;  // 显示模态框
    },
    // 删除用户
    deleteUser(id) {
      this.users = this.users.filter(user => user.id !== id);  // 从数组中删除用户
    },
    // 保存用户（添加或编辑）
    saveUser() {
      if (this.isEditMode) {
        // 编辑用户
        const index = this.users.findIndex(user => user.id === this.currentUser.id);
        if (index !== -1) {
          this.$set(this.users, index, { ...this.currentUser });  // 使用 $set 确保响应式更新
        }
      } else {
        // 添加新用户
        const newUser = {
          id: this.users.length + 1,
          ...this.currentUser
        };
        this.users.push(newUser);
      }
      this.closeModal();  // 关闭模态框
    },
    // 关闭模态框
    closeModal() {
      this.showModal = false;  // 隐藏模态框
    }
  }
};
</script>

<style scoped>
/* 你可以根据需求在这里添加自定义样式 */
</style>
