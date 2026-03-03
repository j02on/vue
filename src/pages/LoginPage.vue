<script setup lang="ts">
import { reactive } from 'vue';
import LOGO from '../assets/LOGO.vue';
import Button from '../components/Button.vue';
import Inputs from '../components/Inputs.vue';

const state = reactive({
  id: '',
  password: '',
});

const handleLogin = () => {
  console.log('아이디:', state.id);
  console.log('비밀번호:', state.password);
};
</script>

<template>
  <div id="login-page-wrapper">
    <div id="input-sub-wrapper">
      <div id="login-wrapper">
        <LOGO :width="103" :height="27" />
        <div id="login-title">로그인</div>
      </div>
      <div id="login-sub-title">똑똑한 수익 관리를 시작하세요</div>
    </div>

    <div class="login-input-group">
      <Inputs
        v-model="state.id"
        label="아이디"
        placeholder="아이디를 입력하세요"
      />

      <Inputs
        v-model="state.password"
        label="비밀번호"
        placeholder="비밀번호를 입력하세요"
        type="password"
      />
    </div>

    <Button @click="handleLogin"> 로그인 </Button>
  </div>
</template>

<style scoped>
#login-page-wrapper {
  display: flex;
  flex-direction: column;
  gap: 100px;
}

#input-sub-wrapper {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.login-input-group {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

#login-wrapper {
  display: flex;
  align-items: end;
  gap: 8px;
}

#login-title {
  font-size: 24px;
  font-weight: 700;
}

#login-sub-title {
  font-size: 20px;
  font-weight: 400;
  color: var(--gray-800);
}
</style>
