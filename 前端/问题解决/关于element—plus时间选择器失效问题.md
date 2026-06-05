## 关于element—plus时间选择器失效问题

```vue
<el-date-picker
v-model="caseComplieList.workTime.startDate"
type="date"
placeholder="选择日期"
width="210px"
>
<span> - </span>
el-date-picker
v-model="caseComplieList.workTime.endDate"
type="date"
placeholder="选择日期"
width="210px"
/>
```

这里使用class和id都是失效的

解决：使用style属性写死在标签里。并附上**!important**

