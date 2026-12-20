<script setup>
import {reactive,ref} from 'vue'
import {useAuthStore} from '../stores/auth.js'
const emit=defineEmits(['registered']),auth=useAuthStore(),error=ref(''),busy=ref(false)
const form=reactive({id:'',name:'',depth:null,x:null,y:null})
async function save(){busy.value=true;error.value='';try{await auth.request('/api/manage/zones',{id:form.id,name:form.name,depth:form.depth,geometry:{x:form.x,y:form.y}});emit('registered');Object.assign(form,{id:'',name:'',depth:null,x:null,y:null})}catch(e){error.value=e.message}finally{busy.value=false}}
</script>
<template><section class="zone-registration"><h2>Register a zone</h2><p>Enter reviewed site configuration. Diagram coordinates alone do not establish a surveyed location or a connected positioning system.</p><form @submit.prevent="save"><label>Zone ID<input v-model="form.id" placeholder="e.g. ZONE-01" required maxlength="100"></label><label>Name<input v-model="form.name" placeholder="e.g. North pit" required maxlength="100"></label><label>Depth<input v-model.number="form.depth" placeholder="e.g. 120" type="number" step="any" required></label><label>Diagram X<input v-model.number="form.x" placeholder="e.g. 0" type="number" step="any" required></label><label>Diagram Y<input v-model.number="form.y" placeholder="e.g. 0" type="number" step="any" required></label><p v-if="error" role="alert">{{error}}</p><button :disabled="busy">{{ busy ? 'Saving…' : 'Register zone' }}</button></form></section></template>

<style scoped>
.zone-registration form{display:grid;gap:8px}
.zone-registration label{display:block;color:#bbcac6;font-size:12px;margin-bottom:8px}
.zone-registration input{display:block;width:100%;min-height:44px;margin-top:6px;padding:10px 12px;border:1px solid #486276;border-radius:7px;background:#061a2c;color:#e4eff9;font:inherit;font-size:14px;box-sizing:border-box}
.zone-registration input::placeholder{color:#8297a9;opacity:1}
.zone-registration input:focus-visible{outline:2px solid #00b8a9;outline-offset:1px;border-color:#00b8a9}
.zone-registration button{min-height:40px;padding:9px 14px;border-radius:7px;background:#00b8a9;color:#00423c;font-size:13px;font-weight:600}
.zone-registration button:disabled{opacity:.6;cursor:wait}
</style>
