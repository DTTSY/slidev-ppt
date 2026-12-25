---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: assets/bg.jpg
# some information about your slides (markdown enabled)
title: 转正述职报告 - 邓涛
info: |
  ##
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 35min
mdc: true
---

# 转正答辩

<div class="text-xl text-gray-500 mt-4">
  脚踏实地 · 快速融入 · 持续成长
</div>

<div class="pt-12 text-base  flex justify-center gap-8">
  <span>汇报人：<strong>邓涛</strong></span>
  <span>岗位：<strong>PMO</strong></span>
  <span>日期：<strong>2026年12月</strong></span>
</div>

---
transition: fade-out
---

# 汇报目录

<div class="grid grid-cols-4 gap-4 mt-14">
  <div class="p-4 rounded-xl border border-blue-200 bg-blue-50/40 flex flex-col justify-between h-52">
    <div class="text-3xl font-bold text-blue-600">1</div>
    <div>
      <div class="text-lg font-bold mb-1">自我介绍</div>
      <!-- <div class="text-xs text-gray-500">个人背景、技能树与岗位定位</div> -->
    </div>
  </div>
  <div class="p-4 rounded-xl border border-indigo-200 bg-indigo-50/40 flex flex-col justify-between h-52">
    <div class="text-3xl font-bold text-indigo-600">2</div>
    <div>
      <div class="text-lg font-bold mb-1">工作内容</div>
      <!-- <div class="text-xs text-gray-500">核心项目落地、日常产出与成果</div> -->
    </div>
  </div>
  <div class="p-4 rounded-xl border border-amber-200 bg-amber-50/40 flex flex-col justify-between h-52">
    <div class="text-3xl font-bold text-amber-600">3</div>
    <div>
      <div class="text-lg font-bold mb-1">自我评价</div>
      <!-- <div class="text-xs text-gray-500">核心优势、待改进项与行动计划</div> -->
    </div>
  </div>
  <div class="p-4 rounded-xl border border-purple-200 bg-purple-50/40 flex flex-col justify-between h-52">
    <div class="text-3xl font-bold text-purple-600">4</div>
    <div>
      <div class="text-lg font-bold mb-1">心得体会</div>
      <!-- <div class="text-xs text-gray-500">角色转变感悟与转正后规划</div> -->
    </div>
  </div>
</div>

---

# 1 自我介绍

<div class="flex items-center justify-between px-5 py-3 mb-5 rounded-xl bg-blue-50 border border-blue-100">
  <div class="flex items-baseline gap-3">
    <span class="text-2xl font-bold text-gray-900">邓涛</span>
    <!-- <span class="text-sm font-medium text-blue-700">AI 应用开发工程师</span> -->
  </div>
  <div class="text-sm text-gray-600 flex gap-10">
    <span>西南石油大学 · 计算机科学与技术 · 硕士</span>
    <!-- <span>|</span> -->
    <span>研究方向：NLP / 知识检索 / 大模型应用</span>
  </div>
</div>

<div class="grid grid-cols-3 gap-4">
  <!-- 卡片 1：教育与基础 -->
  <div class="p-5 rounded-xl border-t-4 border-t-blue-500 bg-gray-50 shadow-sm">
    <div class="text-xs font-semibold text-blue-600 uppercase tracking-wider">01 · 教育背景</div>
    <div class="text-lg font-bold mt-1 mb-3">本硕深耕计算机领域</div>
    <ul class="text-sm text-gray-600 space-y-2">
      <li><strong>西南石油大学：</strong>计算机科学与技术本硕（2019–2026）</li>
      <li><strong>专业基础：</strong>软件工程，组成原理，计算机网络，深度学习、NLP、算法设计</li>
      <li><strong>英语与荣誉：</strong>CET-6，获研究生学业奖学金</li>
    </ul>
  </div>

  <!-- 卡片 2：工程与大模型实战 -->
  <div class="p-5 rounded-xl border-t-4 border-t-indigo-500 bg-gray-50 shadow-sm">
    <div class="text-xs font-semibold text-indigo-600 uppercase tracking-wider">02 · 工程实战</div>
    <div class="text-lg font-bold mt-1 mb-3">大模型与 Agent 落地</div>
    <ul class="text-sm text-gray-600 space-y-2">
      <li><strong>Agent 架构开发：</strong>主导 LangGraph + MCP 平台，实现 ReAct Agent工具动态集成</li>
      <li><strong>核心场景落地：</strong>构建数据库 MCP Server（自然语言转 SQL）及 RAG 问答系统</li>
      <li><strong>工程化交付：</strong>熟练掌握 Python，Java，Vue.js生态/ Docker 容器化部署与工程规范</li>
    </ul>
  </div>

  <!-- 卡片 3：科研与学术背书 -->
  <div class="p-5 rounded-xl border-t-4 border-t-emerald-500 bg-gray-50 shadow-sm">
    <div class="text-xs font-semibold text-emerald-600 uppercase tracking-wider">03 · 科研成果</div>
    <div class="text-lg font-bold mt-1 mb-3">论文与专利</div>
    <ul class="text-sm text-gray-600 space-y-2">
      <li><strong>高水平论文：</strong>发表CCF A，SCI-1 Top 1 篇、CSCD-C 1 篇</li>
      <li><strong>知识产权：</strong>专利 2 篇、软件著作权 1 篇</li>
    </ul>
  </div>
</div>

---

# 2 工作内容

<div class="text-sm text-gray-500 mb-6">
  按照集团的培养计划分为三个阶段，稳步推进试用期目标：
</div>

<div class="grid grid-cols-3 gap-5 mt-4">
<div class="p-3 rounded-xl border-t-4 border-t-blue-500 bg-gray-50 shadow-sm">
    <div class="text-xs font-semibold text-blue-600 uppercase tracking-wider">阶段一 · 第 1 个月</div>
    <div class="text-lg font-bold mt-1 mb-3">第八期“星火计划”入职培训</div>
    <ul class="text-sm text-gray-600 space-y-2">
      <li><strong>临港集训（7.1–7.15）：</strong>参加上海临港基地集中培训并顺利结业</li>
      <li><strong>六大核心模块：</strong>学习企业文化、安全生产、核心业务、全球化技能、内控制度及综合实践</li>
      <li><strong>奔赴一线实战：</strong>践行“铁血之旅”精神，结业后深入温宿油田一线实习</li>
    </ul>
  </div>

<div class="p-3 rounded-xl border-t-4 border-t-teal-500 bg-gray-50 shadow-sm">
  <div class="text-xs font-semibold text-teal-600 uppercase tracking-wider">阶段二 · 第 2–4 个月</div>
  <div class="text-lg font-bold mt-1 mb-3">一线实操与工艺沉淀</div>
  <ul class="text-sm text-gray-600 space-y-2">
    <li>扎根<strong>温北采油一线</strong>，掌握泵、抽油机、炉及罐区标准操作</li>
    <li>参与温 5–15 井场<strong>冬防保温改造</strong>与换季隐患排查</li>
    <li>实操<strong>倒油、拉水（日均 7 车）</strong>、设备维保及掺水调节</li>
    <li>沉淀油田采油现场业务经验，赋能后续智慧油田建设</li>
  </ul>
</div>

  <!-- <div class="p-5 rounded-xl border-t-4 border-t-indigo-500 bg-gray-50 shadow-sm">
    <div class="text-xs font-semibold text-indigo-600 uppercase tracking-wider">阶段三 · 第 5–6 个月</div>
    <div class="text-lg font-bold mt-1 mb-3">独立负责与持续优化</div>
    <ul class="text-sm text-gray-600 space-y-2">
      <li>独立跟进 <strong>[重点任务B]</strong> 的全流程闭环</li>
      <li>针对现有痛点提出优化方案并推动落地</li>
      <li>做好项目交接/轮岗准备与知识共享</li>
      <li>完成试用期成果复盘与转正答辩</li>
    </ul>
  </div> -->

<div class="p-3 rounded-xl border-t-4 border-t-indigo-500 bg-gray-50 shadow-sm">
  <div class="text-xs font-semibold text-indigo-600 uppercase tracking-wider">阶段三 · 第 5–6 个月</div>
  <div class="text-lg font-bold mt-1 mb-3">研发融入与 Agent 预研</div>
  <ul class="text-sm text-gray-600 space-y-2">
    <li><strong>环境融入：</strong>完成从一线到研发的角色转换，快速适应团队协作与开发流程</li>
    <li><strong>AI 预研：</strong>开展视觉与语音方向预研，落地岩屑异常识别与 LiveKit 语音 Agent Demo</li>
    <li><strong>复盘优化：</strong>梳理部署运维与安全痛点，提出容器化及后续 CI/CD 改进方案</li>
    <li><strong>平台调研：</strong>调研 OSDU 数据平台，完成 K8S 裸金属部署验证</li>
    <!-- <li>跟进<strong>阿克苏弱电项目</strong>准备，推动预研成果向工程化演进</li> -->
  </ul>
</div>

</div>

---

<div class="flex items-center justify-between border-b border-gray-200 pb-3 mb-5">
  <div>
    <h1 class="!text-2xl !font-bold !m-0 text-slate-800">三月期集团考核结果汇报</h1>
    <!-- <p class="!text-xs text-slate-500 !mt-1 !mb-0">汇报人：邓涛 ｜ 来源：集团校招生管理中心综合评估</p> -->
  </div>
  <div class="px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-emerald-700 text-sm font-semibold flex items-center gap-1.5">
    <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
    考核结论：综合表现达标
  </div>
</div>

<!-- 核心数据指标（突出亮点） -->
<div class="grid grid-cols-3 gap-4 mb-5">
  <div class="p-3.5 rounded-xl bg-blue-50/70 border border-blue-100">
    <div class="text-xs text-blue-600 font-medium">入职培训排名</div>
    <div class="text-2xl font-bold text-blue-900 mt-1">37 <span class="text-sm font-normal text-blue-500">/ 175</span></div>
    <div class="text-xs text-blue-700 mt-1">位列前 21% · 学习能力较强</div>
  </div>

  <div class="p-3.5 rounded-xl bg-emerald-50/70 border border-emerald-100">
    <div class="text-xs text-emerald-600 font-medium">平时表现得分</div>
    <div class="text-2xl font-bold text-emerald-900 mt-1">24.1 <span class="text-sm font-normal text-emerald-500">/ 30</span></div>
    <div class="text-xs text-emerald-700 mt-1">得分率 80.3% · 纪律性强</div>
  </div>

  <div class="p-3.5 rounded-xl bg-teal-50/70 border border-teal-100">
    <div class="text-xs text-teal-600 font-medium">油田一线实习期导师评价</div>
    <div class="text-2xl font-bold text-teal-900 mt-1">良好</div>
    <div class="text-xs text-teal-700 mt-1">具备履职能力 · 完成任务</div>
  </div>
</div>

<!-- 左右分栏：7:5 比例，视觉重心偏向优势 -->
<div class="grid grid-cols-12 gap-5">
  <!-- 左侧：核心优势与肯定 -->
  <div class="col-span-7 rounded-xl bg-white border border-slate-200 shadow-sm">
    <div class="flex items-center gap-2 text-base font-bold text-slate-800 mb-3">
      <span class="w-1.5 h-4 rounded bg-blue-600"></span>
      核心优势与阶段亮点
    </div>
    <ul class="space-y-2.5 text-sm text-slate-700 !pl-4">
      <li>
        <strong class="text-slate-900">学习吸收能力较强：</strong>入职培训期间表现稳健，综合排名进入<strong>前 21%（37/175）</strong>，能够快速适应并掌握集团培训要求。
      </li>
      <li>
        <strong class="text-slate-900">职业素养与纪律性突出：</strong>导员评价<strong>性格沉稳、纪律性较强</strong>，平时成绩优异，并能<strong>积极参与</strong>各项集体活动。
      </li>
      <li>
        <strong class="text-slate-900">具备岗位履职能力：</strong>经导师以及集团校招生管理中心综合评估，实习期间能够基本完成交付的任务，获得<strong>“良好”</strong>评价。
      </li>
    </ul>
  </div>

  <!-- 右侧：不足与改进方向 -->
  <div class="col-span-5 rounded-xl bg-amber-50/40 border border-amber-200/70">
    <div class="flex items-center gap-2 text-base font-bold text-slate-800 mb-3">
      <span class="w-1.5 h-4 rounded bg-amber-500"></span>
      待提升项与改进计划
    </div>
    <ul class="space-y-2.5 text-sm text-slate-700 !pl-4">
      <li>
        <strong class="text-slate-900">英语能力需加强：</strong>培训英语成绩为 51.5/100，后续将结合专业场景加强日常积累，补齐语言短板。
      </li>
      <li>
        <strong class="text-slate-900">提升主动沟通意识：</strong>自身性格偏内向，在保持沉稳优势的同时，将在团队协作中更主动地交流与反馈。
      </li>
      <li>
        <strong class="text-slate-900">下一阶段重点：</strong>在西诺专业实习期间，落实以上改进建议，持续提升专业深度与综合履职水平。
      </li>
    </ul>
  </div>
</div>

---

<div class="flex items-center justify-between border-b border-gray-200 pb-2.5 mb-4">
  <div>
    <h1 class="!text-2xl !font-bold !m-0 text-slate-800">2 工作内容：核心产出总览</h1>
  </div>
  <div class="px-3 py-1 rounded-full bg-blue-50 border border-blue-200 text-blue-700 text-xs font-semibold">
    项目研发 × 工程复盘双主线
  </div>
</div>

<!-- 核心量化概览 -->
<div class="grid grid-cols-4 gap-4 mt-3 mb-5">
  <div class="p-4 rounded-xl bg-blue-50/70 border border-blue-100 text-center">
    <div class="text-3xl font-bold text-blue-600">3 项</div>
    <div class="text-xs text-gray-600 mt-1">AI Agent 与 MCP 预研开发</div>
  </div>
  <div class="p-4 rounded-xl bg-indigo-50/70 border border-indigo-100 text-center">
    <div class="text-3xl font-bold text-indigo-600">1 套</div>
    <div class="text-xs text-gray-600 mt-1">Keycloak 细粒度权限 MCP 方案</div>
  </div>
  <div class="p-4 rounded-xl bg-teal-50/70 border border-teal-100 text-center">
    <div class="text-3xl font-bold text-teal-600">1 份</div>
    <div class="text-xs text-gray-600 mt-1">部署运维与安全隐患复盘</div>
  </div>
  <div class="p-4 rounded-xl bg-amber-50/70 border border-amber-100 text-center">
    <div class="text-3xl font-bold text-amber-600">100%</div>
    <div class="text-xs text-gray-600 mt-1">按期完成月度考核目标</div>
  </div>
</div>

<!-- 两大重点方向卡片 -->
<div class="grid grid-cols-2 gap-5">
  <div class="p-5 rounded-xl border-t-4 border-t-blue-500 bg-gray-50 border border-gray-200 shadow-sm">
    <div class="flex items-center justify-between mb-2.5">
      <span class="font-bold text-base text-slate-800">重点工作一 · AI Agent 与 MCP 核心开发</span>
      <span class="text-xs px-2 py-0.5 rounded bg-blue-100 text-blue-700 font-medium">项目开发</span>
    </div>
    <p class="text-sm text-gray-600 leading-relaxed mb-3">
      围绕油田智能监测与安全交互场景，推进视觉识别、工具鉴权与实时语音三大技术方向预研与原型落地：
    </p>
    <div class="flex flex-wrap gap-2 text-xs">
      <span class="px-2.5 py-1 rounded-md bg-white border border-blue-200 text-blue-700">岩屑图像钻进异常识别 Agent</span>
      <span class="px-2.5 py-1 rounded-md bg-white border border-indigo-200 text-indigo-700">Keycloak 授权 MCP Server</span>
      <span class="px-2.5 py-1 rounded-md bg-white border border-teal-200 text-teal-700">LiveKit 语音 Agent</span>
    </div>
  </div>

  <div class="p-5 rounded-xl border-t-4 border-t-teal-500 bg-gray-50 border border-gray-200 shadow-sm">
    <div class="flex items-center justify-between mb-2.5">
      <span class="font-bold text-base text-slate-800">重点工作二 · 项目复盘与工程化改进</span>
      <span class="text-xs px-2 py-0.5 rounded bg-teal-100 text-teal-700 font-medium">复盘优化</span>
    </div>
    <p class="text-sm text-gray-600 leading-relaxed mb-3">
      结合研发与现场实践复盘部署痛点，针对人工运维低效与漏洞安全风险，输出标准化工程演进建议：
    </p>
    <div class="flex flex-wrap gap-2 text-xs">
      <span class="px-2.5 py-1 rounded-md bg-white border border-rose-200 text-rose-700">手动部署与安全隐患识别</span>
      <span class="px-2.5 py-1 rounded-md bg-white border border-emerald-200 text-emerald-700">容器化部署建议</span>
      <span class="px-2.5 py-1 rounded-md bg-white border border-amber-200 text-amber-700">CI/CD 流水线规划</span>
    </div>
  </div>
</div>

---

<div class="flex items-center justify-between border-b border-gray-200 pb-2.5 mb-4">
  <div>
    <h1 class="!text-2xl !font-bold !m-0 text-slate-800">2 重点工作一：AI Agent 与 MCP 开发</h1>
  </div>
  <div class="px-3 py-1 rounded-full bg-indigo-50 border border-indigo-200 text-indigo-700 text-xs font-semibold">
    感知 · 鉴权 · 语音三线协同
  </div>
</div>

<div class="grid grid-cols-3 gap-4 mt-3">
  <!-- 卡片 1：岩屑识别 Agent -->
  <div class="p-4 rounded-xl border-t-4 border-t-blue-500 bg-gray-50 border border-gray-200 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-1.5">
        <span class="text-xs font-semibold text-blue-600 tracking-wider">01 · 视觉 Agent</span>
        <span class="text-[11px] px-2 py-0.5 rounded bg-blue-100 text-blue-700">原型验证</span>
      </div>
      <div class="text-base font-bold text-slate-800 mb-2">岩屑图片识别钻进异常</div>
      <div class="text-xs text-slate-600 leading-relaxed mb-2">
        <strong>目标：</strong>面向钻井岩屑体积与粒径异常监测，探索基于图像理解的智能识别方法。
      </div>
      <ul class="text-xs text-gray-600 space-y-1.5 !pl-4 leading-relaxed">
        <li>完成岩屑体积与粒径异常识别需求调研</li>
        <li>搭建 <strong>YOLO 分割</strong>测试环境，部署基于 <strong>DeepSeek 图像理解</strong>的岩屑分析 Demo</li>
        <li>围绕图片输入、特征分析与异常研判，设计 Agent 处理方法与流程</li>
      </ul>
    </div>
    <div class="mt-3 pt-2 border-t border-gray-200 text-xs text-blue-700 font-medium">
      产出：测试环境与岩屑分析 Demo
    </div>
  </div>

  <!-- 卡片 2：Keycloak MCP Server -->
  <div class="p-4 rounded-xl border-t-4 border-t-indigo-500 bg-gray-50 border border-gray-200 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-1.5">
        <span class="text-xs font-semibold text-indigo-600 tracking-wider">02 · 安全与鉴权</span>
        <span class="text-[11px] px-2 py-0.5 rounded bg-indigo-100 text-indigo-700">核心架构</span>
      </div>
      <div class="text-base font-bold text-slate-800 mb-2">细粒度权限 MCP Server</div>
      <div class="text-xs text-slate-600 leading-relaxed mb-2">
        <strong>目标：</strong>解决 Agent 调用工具与数据时缺乏统一认证、易越权访问的安全问题。
      </div>
      <ul class="text-xs text-gray-600 space-y-1.5 !pl-4 leading-relaxed">
        <li>集成 <strong>Keycloak</strong> 实现统一身份认证与动态 <strong>OAuth</strong> 鉴权</li>
        <li>基于 <strong>FastMCP</strong> 实现 <strong>Token 保护</strong>与细粒度权限控制，对接 LangChain Agent 与本地 Ollama 模型</li>
        <li>落地 <strong>SQLite 持久化记忆</strong>管理，完成 MCP 通信排查与调试</li>
      </ul>
    </div>
    <div class="mt-3 pt-2 border-t border-gray-200 text-xs text-indigo-700 font-medium">
      产出：支持安全鉴权的 MCP 架构验证
    </div>
  </div>

  <!-- 卡片 3：语音 Agent -->
  <div class="p-4 rounded-xl border-t-4 border-t-teal-500 bg-gray-50 border border-gray-200 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-1.5">
        <span class="text-xs font-semibold text-teal-600 tracking-wider">03 · 实时交互</span>
        <span class="text-[11px] px-2 py-0.5 rounded bg-teal-100 text-teal-700">技术预研</span>
      </div>
      <div class="text-base font-bold text-slate-800 mb-2">LiveKit 语音 Agent</div>
      <div class="text-xs text-slate-600 leading-relaxed mb-2">
        <strong>目标：</strong>验证实时语音交互形态，拓展一线免手操作与智能问答入口。
      </div>
      <ul class="text-xs text-gray-600 space-y-1.5 !pl-4 leading-relaxed">
        <li>开展 AI 语音交互预研，基于 <strong>LiveKit</strong> 搭建实时语音 Agent 原型</li>
        <li>跑通实时语音接入与 Agent 响应调用链路并完成演示验证</li>
        <li>沉淀语音交互技术方案，为后续联动业务工具与知识库做储备</li>
      </ul>
    </div>
    <div class="mt-3 pt-2 border-t border-gray-200 text-xs text-teal-700 font-medium">
      产出：可运行 LiveKit 语音 Demo
    </div>
  </div>
</div>

<!-- 底部能力协同条 -->
<div class="mt-4 px-4 py-2.5 rounded-xl bg-blue-50/60 border border-blue-100 text-xs text-slate-700 flex items-center justify-center gap-3">
  <span class="font-semibold text-blue-700">能力矩阵：</span>
  <span>视觉感知（岩屑异常识别）</span>
  <span class="text-gray-400">＋</span>
  <span>安全鉴权底座（Keycloak MCP Server）</span>
  <span class="text-gray-400">＋</span>
  <span>语音交互（LiveKit Agent）</span>
  <span class="text-gray-400">→</span>
  <span class="font-medium text-slate-800">支撑后续多模态 Agent 工程化集成</span>
</div>

---

<div class="flex items-center justify-between border-b border-gray-200 pb-2.5 mb-4">
  <div>
    <h1 class="!text-2xl !font-bold !m-0 text-slate-800">2 重点工作二：项目复盘与工程化改进</h1>
  </div>
  <div class="px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-emerald-700 text-xs font-semibold">
    从“手动交付”迈向“自动化运维”
  </div>
</div>

<div class="grid grid-cols-2 gap-5 mt-3">
  <!-- 左侧：复盘发现的问题 -->
  <div class="p-4 rounded-xl border-t-4 border-t-rose-500 bg-rose-50/40 border border-rose-200/80 flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-3">
        <span class="font-bold text-base text-rose-800">复盘发现的核心痛点</span>
        <span class="text-[11px] px-2 py-0.5 rounded bg-rose-100 text-rose-700">现状风险</span>
      </div>
      <ul class="space-y-3 text-xs text-slate-700 !pl-4 leading-relaxed">
        <li>
          <strong class="text-slate-900">手动部署与运维成本高：</strong>依赖人工配置环境、打包及启停服务，跨环境差异大，部署排障与版本回滚效率偏低。
        </li>
        <li>
          <strong class="text-slate-900">漏洞与安全隐患突出：</strong>人工维护组件依赖、系统补丁与安全基线易遗漏，密钥与权限边界分散，存在潜在漏洞与安全风险。
        </li>
        <li>
          <strong class="text-slate-900">交付链路缺乏标准化：</strong>开发、测试与运行环境隔离不足，缺少自动化测试、扫描及可追溯的规范化发布闭环。
        </li>
      </ul>
    </div>
    <!-- <div class="mt-3 pt-2 border-t border-rose-200/70 text-[11px] text-rose-800">
      关联实践：同步梳理阿克苏/温宿一线现场业务流程与痛点，推动业务与运维协同改进。
    </div> -->
  </div>

  <!-- 右侧：改进建议 -->
  <div class="p-4 rounded-xl border-t-4 border-t-emerald-500 bg-emerald-50/40 border border-emerald-200/80 flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-3">
        <span class="font-bold text-base text-emerald-800">改进建议与落地路径</span>
        <span class="text-[11px] px-2 py-0.5 rounded bg-emerald-100 text-emerald-700">优化方案</span>
      </div>
      <ul class="space-y-3 text-xs text-slate-700 !pl-4 leading-relaxed">
        <li>
          <strong class="text-slate-900">近期 · 推进容器化部署：</strong>采用 Docker 封装服务模块及依赖环境，消除环境差异，实现快速部署与故障隔离。
        </li>
        <li>
          <strong class="text-slate-900">同步 · 安全基线加固：</strong>引入镜像与依赖漏洞扫描、容器最小权限运行策略。
        </li>
        <li>
          <strong class="text-slate-900">后期 · 建立 CI/CD 自动化流水线：</strong>打通「代码提交 → 自动构建测试 → 安全扫描 → 镜像推送 → 自动部署发布」，降低人工失误并支持快速回滚。
        </li>
      </ul>
    </div>
    <div class="mt-3 pt-2 border-t border-emerald-200/70 text-[11px] text-emerald-800">
      技术衔接：可复用前期 OSDU 谷歌云 K8s 裸金属部署验证经验沉淀容器编排规范。
    </div>
  </div>
</div>

<!-- 底部三阶段演进路线 -->
<div class="grid grid-cols-3 gap-3 mt-4 text-xs">
  <div class="px-3.5 py-2 rounded-lg bg-slate-100 border border-slate-200 flex items-center justify-between">
    <div>
      <div class="font-bold text-slate-800">01 现状复盘</div>
      <div class="text-[11px] text-gray-500">梳理部署、运维及安全短板</div>
    </div>
    <span class="text-[10px] px-1.5 py-0.5 rounded bg-slate-200 text-slate-700">已完成</span>
  </div>
  <div class="px-3.5 py-2 rounded-lg bg-blue-50 border border-blue-200 flex items-center justify-between">
    <div>
      <div class="font-bold text-blue-800">02 容器化与加固</div>
      <div class="text-[11px] text-blue-600">统一镜像部署与安全基线</div>
    </div>
    <span class="text-[10px] px-1.5 py-0.5 rounded bg-blue-100 text-blue-700">建议推进</span>
  </div>
  <div class="px-3.5 py-2 rounded-lg bg-emerald-50 border border-emerald-200 flex items-center justify-between">
    <div>
      <div class="font-bold text-emerald-800">03 CI/CD 流水线</div>
      <div class="text-[11px] text-emerald-600">自动构建、扫描与持续交付</div>
    </div>
    <span class="text-[10px] px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-700">后期规划</span>
  </div>
</div>
---

# 3 自我评价

<div class="grid grid-cols-2 gap-6 mt-8">
  <div class="p-5 rounded-xl bg-emerald-50/50 border border-emerald-200">
    <div class="text-lg font-bold text-emerald-700 mb-4">优势与亮点</div>
    <ul class="text-sm space-y-3 text-gray-700">
      <li>
        <strong>学习与适应能力强：</strong>能快速上手陌生技术栈与业务流程，较短时间内实现从“旁观”到“上手产出”的过渡。
      </li>
      <li>
        <strong>执行力与责任心：</strong>对分配的任务做到“事事有回音”，注重节点交付质量与文档留痕。
      </li>
      <li>
        <strong>主动思考与复盘：</strong>遇到卡点不局限于被动等待，习惯先查资料、做验证再带着方案请教。
      </li>
    </ul>
  </div>

  <div class="p-5 rounded-xl bg-amber-50/50 border border-amber-200">
    <div class="text-lg font-bold text-amber-700 mb-4">不足与改进措施</div>
    <ul class="text-sm space-y-3 text-gray-700">
      <li>
        <strong>业务全局观有待加强：</strong>目前更聚焦局部实现。<br>
        <span class="text-xs text-amber-800">→ 改进：多参与上下游评审，主动梳理端到端业务链路。</span>
      </li>
      <li>
        <strong>复杂场景下的风险预判不足：</strong>排期偶有偏乐观。<br>
        <span class="text-xs text-amber-800">→ 改进：拆解任务颗粒度，预留联调与缓冲时间，提前暴露风险。</span>
      </li>
      <li>
        <strong>跨团队沟通表达需更精炼：</strong><br>
        <span class="text-xs text-amber-800">→ 改进：遵循“结论先行”原则，提升汇报与对齐效率。</span>
      </li>
    </ul>
  </div>
</div>

---

# 4 心得体会与未来展望

<div class="grid grid-cols-12 gap-6 mt-6">
  <div class="col-span-7 space-y-4">
    <div class="p-4 rounded-xl bg-gray-50 border-l-4 border-l-blue-500">
      <div class="font-bold text-sm text-gray-800">从“学生思维”到“职场/工程思维”</div>
      <p class="text-xs text-gray-600 mt-1 leading-relaxed">
        校园项目重在“跑通”，而实际工作更看重稳定性、可维护性与交付价值。学会站在用户和团队协作的角度审视每一份产出。
      </p>
    </div>
    <div class="p-4 rounded-xl bg-gray-50 border-l-4 border-l-teal-500">
      <div class="font-bold text-sm text-gray-800">沟通是降低试错成本的最佳方式</div>
      <p class="text-xs text-gray-600 mt-1 leading-relaxed">
        遇到模糊需求及时对齐，遇到阻塞问题带着初步排查结论主动求助，既能提效也能快速汲取前辈经验。
      </p>
    </div>
    <div class="p-2 rounded-xl bg-gray-50 border-l-4 border-l-indigo-500">
      <div class="font-bold text-sm text-gray-800">持续沉淀才能形成个人复利</div>
      <p class="text-xs text-gray-600 mt-1 leading-relaxed">
        将日常踩坑、技术调研与复盘总结结构化沉淀下来，既是团队资产，也是个人成长的清晰轨迹。
      </p>
    </div>
  </div>

  <div class="col-span-5 p-5 rounded-xl bg-indigo-50/40 border border-indigo-200 flex flex-col justify-between">
    <div>
      <div class="text-lg font-bold text-indigo-700 mb-3">转正后工作展望</div>
      <div class="space-y-3 text-sm text-gray-700">
        <div>
          <div class="font-semibold text-indigo-600">短期（3–6个月）</div>
          <p class="text-xs text-gray-600 mt-0.5">跟进核心业务，顺利完成轮岗衔接，具备独立负责项目的能力。做好项目交接，轮岗准备与知识共享</p>
        </div>
        <div>
          <div class="font-semibold text-indigo-600">中期（6–12个月）</div>
          <p class="text-xs text-gray-600 mt-0.5">拓宽技术与业务深度，在提质增效或专项攻坚中贡献更高价值。</p>
        </div>
      </div>
    </div>
    <div class="text-s pt-3 border-t border-indigo-100">
      感谢领导与团队伙伴试用期内的悉心<br>指导与包容！
    </div>
  </div>
</div>

---
layout: center
class: text-center
---

# 感谢垂听，敬请指正！

<div class="text-base text-gray-500 mt-4">
  Q & A
</div>

<div class="mt-10 text-sm text-gray-400">
  汇报人：邓涛 · PMO
</div>
