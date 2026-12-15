---
title: "主流大模型价格·能力·性价比横评（2026-12）：最新模型与同厂代际对比"
date: 2026-08-17
categories: ai
---

# 主流大模型价格、能力与性价比横评（2026-12 版）

## 版本与更新记录

> **v3.9** · 2026-12-15（同步 Qwen4-Max / Qwen3.8-Flash；补齐 OpenAI Astra 旗舰代际）
> **v3.8** · 2026-12-15（代际能力面板补齐 1214 最新版）
> **v3.7** · 2026-12-15（合并能力图为双面板；梯队三表压成速览；其余不变）
> **v3.6** · 2026-12-15（恢复点击表头排序；结构重组：最新模型横评 → 同厂代际对比 → 历史价格；新增价格条形图、Terminal-Bench 4.1 对比图、DeepSeek 代际跃升图；同步 12 月最新模型）
> **v3.5** · 2026-12-15（恢复 SVG 价格条形图，其余保持压缩版）
> **v3.4** · 2026-12-15（全篇压缩：删重复表述，数据、结论不变）
> **v3.3** · 2026-12-15（口径勘误：峰谷含法定节假日、Pro ② 月成本、第三方美元价、图表读法）
> **v3.2** · 2026-12-15（对照官方更新日志校准 1214 数据，补 10/17、11/13 节点）
> **v3.1** · 2026-12-15（V4.1-Flash-1214 发布：昇腾 950DT 联合训练 + CUA；同价）
> **v3.0** · 2026-09-15（结构重组：横评 → 价格史 → 购买 → 建议 → 选型 → 时间线）
> **v2.2** · 2026-09-15（V4.1-Flash 换代；峰谷确认工作日）· **v2.1**（09-09 Flash 降价）· **v2.0**（08-27 GLM-5.3-Flash 入局）· **初版** 2026-08-17

2026-08-13 DeepSeek 官宣调价（8/17 生效）；9/10 Flash 降价并换代 V4.1-Flash；10/17 迭代 1017 版；11/13 开放全家桶应用 API；12/14 发布 1214 版（英伟达 GPU + 昇腾 950DT 联合训练、支持电脑操作），价格不变。截至 2026-12-15：OpenAI 于 12/11 发布 GPT-6.3 Astra，智谱上线 GLM-5.4，Anthropic 更新至 Opus 5.5 / Sonnet 5.5 / Fable 5.2，阿里 Qwen4-Max 为当前旗舰（Qwen3.8-Flash 为最新 Flash）。本文汇总跨厂商最新横评、同厂代际对比、历次价格、购买入口与选型建议。

---

## 一、最新模型横评（跨厂商 · 截至 2026-12-15）

> 单位：元 / 百万 tokens，美元按 ≈7 折算；DeepSeek 为「空闲 / 高峰」区间。**点击表头可切换该维度正序 / 反序。**

<style>
#llm-price-table{width:100%;border-collapse:collapse;margin:14px 0;font-size:14px;line-height:1.6}
#llm-price-table th,#llm-price-table td{padding:7px 9px;border:1px solid #e0e0e0;text-align:left}
#llm-price-table th{background:#f5f5f5}
#llm-price-table th[data-sortable]{cursor:pointer;user-select:none}
#llm-price-table td{white-space:nowrap}
#llm-price-table td:last-child{white-space:normal}
</style>

<table id="llm-price-table">
<thead>
<tr>
<th data-sortable data-col="0" data-label="模型">模型</th>
<th>厂商</th>
<th data-sortable data-col="2" data-label="输入（命中）">输入<br><small>缓存命中</small></th>
<th data-sortable data-col="3" data-label="输入（未命中）">输入<br><small>缓存未命中</small></th>
<th data-sortable data-col="4" data-label="输出">输出</th>
<th data-sortable data-col="5" data-label="上下文">上下文</th>
<th>备注</th>
</tr>
</thead>
<tbody>
<tr><td><b>GLM-5.3-Flash</b></td><td>智谱</td><td data-v="0.23">0.23</td><td data-v="0.8">0.8</td><td data-v="2.8">2.8</td><td data-v="1000000">1M</td><td>原生多模态；MIT 开源可自托管；2026-12 官价（发布时 0.21 / 1.05 / 3.5）</td></tr>
<tr><td><b>GPT-6 Luna</b></td><td>OpenAI</td><td data-v="0.07">≈0.07</td><td data-v="0.7">≈0.7</td><td data-v="3.5">≈3.5</td><td data-v="1050000">1.05M</td><td>最省档；高吞吐</td></tr>
<tr><td><b>Claude Haiku 5.5</b></td><td>Anthropic</td><td data-v="0.07">≈0.07</td><td data-v="0.7">≈0.7</td><td data-v="3.5">≈3.5</td><td data-v="NaN">—</td><td>最快最省</td></tr>
<tr><td><b>DeepSeek V4.1-Flash-1214</b></td><td>DeepSeek</td><td data-v="0.02">0.02 / 0.04</td><td data-v="1.0">1.0 / 2.0</td><td data-v="4.0">4.0 / 8.0</td><td data-v="1000000">1M</td><td>原生视觉；2500 并发；CUA；12/14 更新</td></tr>
<tr><td><b>GLM-5.3-FlashX</b></td><td>智谱</td><td data-v="0.57">0.57</td><td data-v="2">2</td><td data-v="7">7</td><td data-v="1000000">1M</td><td>Flash 加强版；多模态</td></tr>
<tr><td><b>DeepSeek V4-Pro-0813</b></td><td>DeepSeek</td><td data-v="0.15">0.15 / 0.30</td><td data-v="4.5">4.5 / 9.0</td><td data-v="13.5">13.5 / 27.0</td><td data-v="1000000">1M</td><td>旗舰推理档；无视觉；500 并发</td></tr>
<tr><td><b>GLM-5.4</b></td><td>智谱</td><td data-v="2">2</td><td data-v="8">8</td><td data-v="28">28</td><td data-v="1000000">1M</td><td>Loop Transformer；新增视觉；泛 Coding</td></tr>
<tr><td><b>GPT-6.1 Terra</b></td><td>OpenAI</td><td data-v="0.35">≈0.35</td><td data-v="7">≈7</td><td data-v="35">≈35</td><td data-v="1050000">1.05M</td><td>视觉推理 / 电脑操作</td></tr>
<tr><td><b>Qwen3.8-Flash</b></td><td>阿里云</td><td data-v="0.1">0.1</td><td data-v="0.8">0.8</td><td data-v="2.7">2.7</td><td data-v="1000000">1M</td><td>最新多模态 Flash；高并发低成本</td></tr>
<tr><td><b>Qwen4-Max</b></td><td>阿里云</td><td data-v="0.5">0.5</td><td data-v="10">10</td><td data-v="30">30</td><td data-v="1000000">1M</td><td>新一代旗舰多模态；文本/图像/视频理解；深度思考</td></tr>
<tr><td><b>GPT-6.2 Sol</b></td><td>OpenAI</td><td data-v="0.70">≈0.70</td><td data-v="14">≈14</td><td data-v="70">≈70</td><td data-v="1050000">1.05M</td><td>平衡智能与成本</td></tr>
<tr><td><b>Claude Sonnet 5.5</b></td><td>Anthropic</td><td data-v="0.70">≈0.70</td><td data-v="14">≈14</td><td data-v="70">≈70</td><td data-v="1000000">1M</td><td>比 Sonnet 5 快 30%、典型任务省至多 30%</td></tr>
<tr><td><b>Claude Opus 5.5</b></td><td>Anthropic</td><td data-v="1.4">≈1.4</td><td data-v="28">≈28</td><td data-v="140">≈140</td><td data-v="1000000">1M</td><td>旗舰 agentic coding</td></tr>
<tr><td><b>GPT-6.3 Astra</b></td><td>OpenAI</td><td data-v="2.8">≈2.8</td><td data-v="56">≈56</td><td data-v="280">≈280</td><td data-v="1050000">1.05M</td><td>原生音视频；24h 持久模式；TB4.1 67.3%</td></tr>
<tr><td><b>Claude Fable 5.2</b></td><td>Anthropic</td><td data-v="1.4">≈1.4</td><td data-v="56">≈56</td><td data-v="280">≈280</td><td data-v="NaN">—</td><td>顶级长程 Agent</td></tr>
</tbody>
</table>

<script>
(function () {
  var table = document.getElementById('llm-price-table');
  if (!table || !table.tHead) return;
  var ths = table.querySelectorAll('th[data-sortable]');
  Array.prototype.forEach.call(ths, function (th) {
    th.addEventListener('click', function () {
      var tbody = table.tBodies[0];
      var rows = Array.prototype.slice.call(tbody.rows);
      var col = parseInt(th.getAttribute('data-col'), 10);
      var dir = th.getAttribute('data-dir') === 'asc' ? 'desc' : 'asc';
      Array.prototype.forEach.call(ths, function (o) {
        if (o !== th) { o.removeAttribute('data-dir'); o.innerHTML = o.getAttribute('data-label'); }
      });
      th.setAttribute('data-dir', dir);
      rows.sort(function (a, b) {
        var av = a.cells[col].getAttribute('data-v');
        var bv = b.cells[col].getAttribute('data-v');
        if (col === 0) {
          av = a.cells[0].textContent.trim();
          bv = b.cells[0].textContent.trim();
          return dir === 'asc' ? av.localeCompare(bv, 'zh') : bv.localeCompare(av, 'zh');
        }
        av = parseFloat(av); bv = parseFloat(bv);
        if (isNaN(av)) av = Infinity;
        if (isNaN(bv)) bv = Infinity;
        return dir === 'asc' ? av - bv : bv - av;
      });
      rows.forEach(function (r) { tbody.appendChild(r); });
      th.innerHTML = th.getAttribute('data-label') + (dir === 'asc' ? ' ▲' : ' ▼');
    });
  });
})();
</script>

<div style="margin:16px auto;">
<svg viewBox="0 0 880 770" xmlns="http://www.w3.org/2000/svg" role="img" style="width:100%;height:auto;max-width:860px;font-family:-apple-system,Segoe UI,Microsoft YaHei,sans-serif;">
<text x="160" y="20" font-size="15" font-weight="bold" fill="#222">最新模型价格对比：元 / 百万 tokens（对数刻度，2026-12-15）</text>
<line x1="160.0" y1="38" x2="160.0" y2="712" stroke="#ddd" stroke-width="1"/>
<text x="160.0" y="34" font-size="9" fill="#999" text-anchor="middle">0.5</text>
<line x1="230.5" y1="38" x2="230.5" y2="712" stroke="#ddd" stroke-width="1"/>
<text x="230.5" y="34" font-size="9" fill="#999" text-anchor="middle">1</text>
<line x1="342.3" y1="38" x2="342.3" y2="712" stroke="#ddd" stroke-width="1"/>
<text x="342.3" y="34" font-size="9" fill="#999" text-anchor="middle">3</text>
<line x1="464.7" y1="38" x2="464.7" y2="712" stroke="#ddd" stroke-width="1"/>
<text x="464.7" y="34" font-size="9" fill="#999" text-anchor="middle">10</text>
<line x1="576.5" y1="38" x2="576.5" y2="712" stroke="#ddd" stroke-width="1"/>
<text x="576.5" y="34" font-size="9" fill="#999" text-anchor="middle">30</text>
<line x1="699.0" y1="38" x2="699.0" y2="712" stroke="#ddd" stroke-width="1"/>
<text x="699.0" y="34" font-size="9" fill="#999" text-anchor="middle">100</text>
<line x1="810.7" y1="38" x2="810.7" y2="712" stroke="#ddd" stroke-width="1"/>
<text x="810.7" y="34" font-size="9" fill="#999" text-anchor="middle">300</text>
<text x="150" y="56" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Qwen3.8-Flash</text>
<rect x="160" y="48" width="171.6" height="14" fill="#ff7f0e" rx="2" opacity="0.9"/>
<text x="335.6" y="59" font-size="10.5" fill="#333">2.7</text>
<rect x="160" y="67" width="47.8" height="10" fill="#ff7f0e" rx="2" opacity="0.35"/>
<text x="211.8" y="75" font-size="9.5" fill="#666">0.8</text>
<text x="150" y="100" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GLM-5.3-Flash</text>
<rect x="160" y="92" width="175.3" height="14" fill="#9467bd" rx="2" opacity="0.9"/>
<text x="339.3" y="103" font-size="10.5" fill="#333">2.8</text>
<rect x="160" y="111" width="47.8" height="10" fill="#9467bd" rx="2" opacity="0.35"/>
<text x="211.8" y="119" font-size="9.5" fill="#666">0.8</text>
<text x="150" y="144" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GPT-6 Luna</text>
<rect x="160" y="136" width="198.0" height="14" fill="#2ca02c" rx="2" opacity="0.9"/>
<text x="362.0" y="147" font-size="10.5" fill="#333">≈3.5</text>
<rect x="160" y="155" width="34.2" height="10" fill="#2ca02c" rx="2" opacity="0.35"/>
<text x="198.2" y="163" font-size="9.5" fill="#666">≈0.7</text>
<text x="150" y="188" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Claude Haiku 5.5</text>
<rect x="160" y="180" width="198.0" height="14" fill="#d62728" rx="2" opacity="0.9"/>
<text x="362.0" y="191" font-size="10.5" fill="#333">≈3.5</text>
<rect x="160" y="199" width="34.2" height="10" fill="#d62728" rx="2" opacity="0.35"/>
<text x="198.2" y="207" font-size="9.5" fill="#666">≈0.7</text>
<text x="150" y="232" font-size="12" fill="#333" text-anchor="end" font-weight="bold">DeepSeek V4.1-Flash</text>
<rect x="160" y="224" width="282.0" height="14" fill="#1f77b4" rx="2" opacity="0.45"/>
<rect x="160" y="224" width="211.5" height="14" fill="#1f77b4" rx="2" opacity="0.9"/>
<text x="446.0" y="235" font-size="10.5" fill="#333">4~8</text>
<rect x="160" y="243" width="141.0" height="10" fill="#1f77b4" rx="2" opacity="0.2"/>
<rect x="160" y="243" width="70.5" height="10" fill="#1f77b4" rx="2" opacity="0.45"/>
<text x="305.0" y="251" font-size="9.5" fill="#666">1.0~2.0</text>
<text x="150" y="276" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GLM-5.3-FlashX</text>
<rect x="160" y="268" width="268.5" height="14" fill="#9467bd" rx="2" opacity="0.9"/>
<text x="432.5" y="279" font-size="10.5" fill="#333">7</text>
<rect x="160" y="287" width="141.0" height="10" fill="#9467bd" rx="2" opacity="0.35"/>
<text x="305.0" y="295" font-size="9.5" fill="#666">2.0</text>
<text x="150" y="320" font-size="12" fill="#333" text-anchor="end" font-weight="bold">DeepSeek V4-Pro</text>
<rect x="160" y="312" width="405.8" height="14" fill="#1f77b4" rx="2" opacity="0.45"/>
<rect x="160" y="312" width="335.3" height="14" fill="#1f77b4" rx="2" opacity="0.9"/>
<text x="569.8" y="323" font-size="10.5" fill="#333">13.5~27</text>
<rect x="160" y="331" width="294.0" height="10" fill="#1f77b4" rx="2" opacity="0.2"/>
<rect x="160" y="331" width="223.5" height="10" fill="#1f77b4" rx="2" opacity="0.45"/>
<text x="458.0" y="339" font-size="9.5" fill="#666">4.5~9.0</text>
<text x="150" y="364" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GLM-5.4</text>
<rect x="160" y="356" width="409.5" height="14" fill="#9467bd" rx="2" opacity="0.9"/>
<text x="573.5" y="367" font-size="10.5" fill="#333">28</text>
<rect x="160" y="375" width="282.0" height="10" fill="#9467bd" rx="2" opacity="0.35"/>
<text x="446.0" y="383" font-size="9.5" fill="#666">8.0</text>
<text x="150" y="408" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Qwen4-Max</text>
<rect x="160" y="400" width="416.5" height="14" fill="#ff7f0e" rx="2" opacity="0.9"/>
<text x="580.5" y="411" font-size="10.5" fill="#333">30</text>
<rect x="160" y="419" width="304.7" height="10" fill="#ff7f0e" rx="2" opacity="0.35"/>
<text x="468.7" y="427" font-size="9.5" fill="#666">10.0</text>
<text x="150" y="452" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GPT-6.1 Terra</text>
<rect x="160" y="444" width="432.2" height="14" fill="#2ca02c" rx="2" opacity="0.9"/>
<text x="596.2" y="455" font-size="10.5" fill="#333">≈35</text>
<rect x="160" y="463" width="268.5" height="10" fill="#2ca02c" rx="2" opacity="0.35"/>
<text x="432.5" y="471" font-size="9.5" fill="#666">≈7.0</text>
<text x="150" y="496" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GPT-6.2 Sol</text>
<rect x="160" y="488" width="502.7" height="14" fill="#2ca02c" rx="2" opacity="0.9"/>
<text x="666.7" y="499" font-size="10.5" fill="#333">≈70</text>
<rect x="160" y="507" width="339.0" height="10" fill="#2ca02c" rx="2" opacity="0.35"/>
<text x="503.0" y="515" font-size="9.5" fill="#666">≈14.0</text>
<text x="150" y="540" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Claude Sonnet 5.5</text>
<rect x="160" y="532" width="502.7" height="14" fill="#d62728" rx="2" opacity="0.9"/>
<text x="666.7" y="543" font-size="10.5" fill="#333">≈70</text>
<rect x="160" y="551" width="339.0" height="10" fill="#d62728" rx="2" opacity="0.35"/>
<text x="503.0" y="559" font-size="9.5" fill="#666">≈14.0</text>
<text x="150" y="584" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Claude Opus 5.5</text>
<rect x="160" y="576" width="573.2" height="14" fill="#d62728" rx="2" opacity="0.9"/>
<text x="737.2" y="587" font-size="10.5" fill="#333">≈140</text>
<rect x="160" y="595" width="409.5" height="10" fill="#d62728" rx="2" opacity="0.35"/>
<text x="573.5" y="603" font-size="9.5" fill="#666">≈28.0</text>
<text x="150" y="628" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GPT-6.3 Astra</text>
<rect x="160" y="620" width="643.7" height="14" fill="#2ca02c" rx="2" opacity="0.9"/>
<text x="807.7" y="631" font-size="10.5" fill="#333">≈280</text>
<rect x="160" y="639" width="480.0" height="10" fill="#2ca02c" rx="2" opacity="0.35"/>
<text x="644.0" y="647" font-size="9.5" fill="#666">≈56.0</text>
<text x="150" y="672" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Claude Fable 5.2</text>
<rect x="160" y="664" width="643.7" height="14" fill="#d62728" rx="2" opacity="0.9"/>
<text x="807.7" y="675" font-size="10.5" fill="#333">≈280</text>
<rect x="160" y="683" width="480.0" height="10" fill="#d62728" rx="2" opacity="0.35"/>
<text x="644.0" y="691" font-size="9.5" fill="#666">≈56.0</text>
<rect x="160" y="746" width="14" height="8" fill="#1f77b4" rx="1" opacity="0.9"/><text x="178" y="754" font-size="9.5" fill="#555">输出价（深色=空闲，浅色延伸=高峰）</text>
<rect x="410" y="746" width="14" height="8" fill="#1f77b4" rx="1" opacity="0.35"/><text x="428" y="754" font-size="9.5" fill="#555">输入价（缓存未命中）</text>
</svg></div>

> 📌 **怎么读价格图**：模型自上而下按输出价从低到高排列，横轴是元/百万 tokens（对数刻度）。每个模型两条横柱：上方深色=输出、下方浅色=输入（缓存未命中）；DeepSeek 的条为「空闲~高峰」区间（深色段=空闲，浅色延伸=高峰）。一眼可见：**Qwen3.8-Flash 输出最低（2.7 元），紧接 GLM-5.3-Flash（2.8 元）；GPT-6.3 Astra 与 Claude Fable 5.2 最高（≈280 元，相差约 104 倍）**。

### 能力对比：跨厂商 Terminal-Bench 4.1 + DeepSeek 代际跃升

<div style="margin:16px auto;">
<svg viewBox="0 0 860 536" xmlns="http://www.w3.org/2000/svg" role="img" style="width:100%;height:auto;max-width:840px;font-family:-apple-system,Segoe UI,Microsoft YaHei,sans-serif;">
<text x="20" y="22" font-size="15" font-weight="bold" fill="#222">能力对比：跨厂商 Terminal-Bench 4.1 与 DeepSeek 代际能力（%）</text>
<text x="20" y="42" font-size="11" fill="#666">① 跨厂商 Terminal-Bench 4.1（2026-12）</text>
<text x="182" y="67" font-size="12" fill="#333" text-anchor="end" font-weight="bold">GPT-6.3 Astra</text>
<rect x="190" y="50" width="605.7" height="22" fill="#2ca02c" rx="3" opacity="0.85"/>
<text x="801.7" y="66" font-size="11" fill="#333" font-weight="bold">67.3</text>
<text x="182" y="109" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Claude Opus 5.5</text>
<rect x="190" y="92" width="592.2" height="22" fill="#d62728" rx="3" opacity="0.85"/>
<text x="788.2" y="108" font-size="11" fill="#333" font-weight="bold">65.8</text>
<text x="182" y="151" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Claude Fable 5.2</text>
<rect x="190" y="134" width="592.2" height="22" fill="#d62728" rx="3" opacity="0.85"/>
<text x="788.2" y="150" font-size="11" fill="#333" font-weight="bold">65.8</text>
<text x="182" y="193" font-size="12" fill="#333" text-anchor="end" font-weight="bold">Gemini 4 Neon</text>
<rect x="190" y="176" width="550.8" height="22" fill="#7f7f7f" rx="3" opacity="0.85"/>
<text x="746.8" y="192" font-size="11" fill="#333" font-weight="bold">61.2</text>
<text x="182" y="235" font-size="12" fill="#333" text-anchor="end" font-weight="bold">DeepSeek V4.1-Flash-1214</text>
<rect x="190" y="218" width="549.9" height="22" fill="#1f77b4" rx="3" opacity="0.85"/>
<text x="745.9" y="234" font-size="11" fill="#333" font-weight="bold">61.1</text>
<text x="190" y="292" font-size="9" fill="#888">横轴：得分（0–70）；来源：OpenAI / Anthropic / 量子位</text>
<line x1="20" y1="310" x2="840" y2="310" stroke="#e5e5e5" stroke-width="1"/>
<text x="20" y="336" font-size="11" fill="#666">② DeepSeek V4.1-Flash 代际能力：9/10 → 1017 → 1214（官方指标，%）</text>
<rect x="20" y="348" width="255" height="150" rx="6" fill="#fafafa" stroke="#e6e6e6"/>
<rect x="20" y="348" width="255" height="22" rx="6" fill="#9ecae1" opacity="0.9"/>
<text x="28" y="363" font-size="10.5" fill="#fff" font-weight="bold">9/10 · 2026-09-10</text>
<text x="28" y="388" font-size="8.5" fill="#444">TB2.1</text>
<rect x="108" y="380" width="83.4" height="9" fill="#9ecae1" rx="2" opacity="0.85"/>
<text x="204" y="388" font-size="8.5" fill="#333" font-weight="bold">90.6</text>
<text x="28" y="410" font-size="8.5" fill="#444">DeepSWE</text>
<rect x="108" y="402" width="68.3" height="9" fill="#9ecae1" rx="2" opacity="0.85"/>
<text x="204" y="410" font-size="8.5" fill="#333" font-weight="bold">74.2</text>
<text x="28" y="432" font-size="8.5" fill="#444">GPQA</text>
<rect x="108" y="424" width="83.6" height="9" fill="#9ecae1" rx="2" opacity="0.85"/>
<text x="204" y="432" font-size="8.5" fill="#333" font-weight="bold">90.9</text>
<text x="28" y="454" font-size="8.5" fill="#444">HLE</text>
<rect x="108" y="446" width="33.9" height="9" fill="#9ecae1" rx="2" opacity="0.85"/>
<text x="204" y="454" font-size="8.5" fill="#333" font-weight="bold">36.8</text>
<text x="28" y="476" font-size="8.5" fill="#444">TB4.0</text>
<rect x="108" y="468" width="28.7" height="9" fill="#9ecae1" rx="2" opacity="0.85"/>
<text x="204" y="476" font-size="8.5" fill="#333" font-weight="bold">31.2</text>
<rect x="293" y="348" width="255" height="150" rx="6" fill="#fafafa" stroke="#e6e6e6"/>
<rect x="293" y="348" width="255" height="22" rx="6" fill="#6baed6" opacity="0.9"/>
<text x="301" y="363" font-size="10.5" fill="#fff" font-weight="bold">1017 · 2026-10-17</text>
<text x="301" y="388" font-size="8.5" fill="#444">TB4.1</text>
<rect x="381" y="380" width="35.8" height="9" fill="#6baed6" rx="2" opacity="0.85"/>
<text x="477" y="388" font-size="8.5" fill="#333" font-weight="bold">38.9</text>
<text x="301" y="410" font-size="8.5" fill="#444">TB4.0</text>
<rect x="381" y="402" width="38.9" height="9" fill="#6baed6" rx="2" opacity="0.85"/>
<text x="477" y="410" font-size="8.5" fill="#333" font-weight="bold">42.3</text>
<text x="301" y="432" font-size="8.5" fill="#444">DeepSWE</text>
<rect x="381" y="424" width="70.8" height="9" fill="#6baed6" rx="2" opacity="0.85"/>
<text x="477" y="432" font-size="8.5" fill="#333" font-weight="bold">77.0</text>
<text x="301" y="454" font-size="8.5" fill="#444">HLE</text>
<rect x="381" y="446" width="39.2" height="9" fill="#6baed6" rx="2" opacity="0.85"/>
<text x="477" y="454" font-size="8.5" fill="#333" font-weight="bold">42.6</text>
<rect x="566" y="348" width="255" height="150" rx="6" fill="#fafafa" stroke="#e6e6e6"/>
<rect x="566" y="348" width="255" height="22" rx="6" fill="#1f77b4" opacity="0.9"/>
<text x="574" y="363" font-size="10.5" fill="#fff" font-weight="bold">1214 · 2026-12-14</text>
<text x="574" y="388" font-size="8.5" fill="#444">TB4.1</text>
<rect x="654" y="380" width="56.2" height="9" fill="#1f77b4" rx="2" opacity="0.85"/>
<text x="750" y="388" font-size="8.5" fill="#333" font-weight="bold">61.1</text>
<text x="574" y="410" font-size="8.5" fill="#444">OSWorld</text>
<rect x="654" y="402" width="76.6" height="9" fill="#1f77b4" rx="2" opacity="0.85"/>
<text x="750" y="410" font-size="8.5" fill="#333" font-weight="bold">83.3</text>
<text x="574" y="432" font-size="8.5" fill="#444">TB Sci</text>
<rect x="654" y="424" width="42.8" height="9" fill="#1f77b4" rx="2" opacity="0.85"/>
<text x="750" y="432" font-size="8.5" fill="#333" font-weight="bold">46.5</text>
<text x="574" y="454" font-size="8.5" fill="#444">ResearchMath</text>
<rect x="654" y="446" width="60.4" height="9" fill="#1f77b4" rx="2" opacity="0.85"/>
<text x="750" y="454" font-size="8.5" fill="#333" font-weight="bold">65.7</text>
<text x="574" y="476" font-size="8.5" fill="#444">SWE-sweep</text>
<rect x="654" y="468" width="12.1" height="9" fill="#1f77b4" rx="2" opacity="0.85"/>
<text x="750" y="476" font-size="8.5" fill="#333" font-weight="bold">13.1</text>
<text x="20" y="526" font-size="9" fill="#888">来源：DeepSeek 官方更新日志（9/10、10/17、12/14）；1017 的 TB4.1 38.9 据爱范儿</text>
</svg></div>

> 📌 **怎么读能力图**：上半部分为跨厂商 Terminal-Bench 4.1 得分，GPT-6.3 Astra 以 67.3% 居首，Claude Opus 5.5 与 Fable 5.2 并列 65.8%，Gemini 4 Neon 61.2%，DeepSeek V4.1-Flash-1214 61.1%；下半部分为 DeepSeek V4.1-Flash 三代能力卡片：9/10（TB2.1 90.6、DeepSWE 74.2、GPQA 90.9、HLE 36.8、TB4.0 31.2）→ 1017（TB4.1 38.9、TB4.0 42.3、DeepSWE 77.0、HLE 42.6）→ **1214 最新版**（TB4.1 61.1、OSWorld 83.3、TB Science 46.5、THU-ResearchMath 65.7、SWE-sweep 13.1）。

**梯队速览（完整排序可点表头）：**

- **输出价**：Qwen3.8-Flash（2.7）最低，GLM-5.3-Flash（2.8）紧随，GPT-6 Luna / Claude Haiku 5.5（≈3.5），DeepSeek V4.1-Flash 4.0 / 8.0；最高为 GPT-6.3 Astra 与 Claude Fable 5.2（≈280，与地板价相差约 104 倍）。相对 V4.1-Flash 空闲价：Qwen3.8-Flash 低 32.5%、GLM-5.3-Flash 低 30%、FlashX 1.75×、Pro 3.4~6.8×、GLM-5.4 7×、Qwen4-Max 7.5×、Sol / Sonnet 5.5 17.5×、Opus 5.5 35×、Astra / Fable 5.2 70×。
- **输入（未命中）**：GPT-6 Luna / Haiku 5.5（≈0.7）最低，Qwen3.8-Flash / GLM-5.3-Flash（0.8）紧随；DeepSeek V4.1-Flash 1.0 / 2.0，Pro 4.5 / 9.0；Qwen4-Max 10；最高为 Astra / Fable 5.2（≈56）。
- **缓存命中**：DeepSeek V4.1-Flash 0.02（命中/未命中 1/50）仍最低，其后 GPT-6 Luna / Haiku 5.5 ≈0.07（1/10）、Qwen3.8-Flash 0.1（1/8）、DeepSeek V4-Pro 0.15（1/30）、GLM-5.3-Flash 0.23（1/3.5）、Qwen4-Max 0.5（1/20）；最高 GPT-6.3 Astra ≈2.8。

**能力梯队（官方 / 第三方口径）：**

| 模型 | 关键能力指标 | 口径 |
|---|---|---|
| DeepSeek V4.1-Flash | Terminal-Bench 2.1 **90.6** / DeepSWE 74.2 / GPQA Diamond 90.9 | DeepSeek 官方 9/10 |
| DeepSeek V4.1-Flash-1214 | Terminal-Bench 4.1 **61.1** / Terminal-Bench Science 0.1 46.5 / SWE-sweep 13.1 / OSWorld V2.1 83.3* / THU-ResearchMath 65.7 | 官方 12/14（*无网 82 题子集） |
| DeepSeek V4-Pro | Terminal-Bench 2.1 87.9 / DeepSWE 62.7 / HLE 42.7（带工具 60.0） | 官方 8/13 |
| GLM-5.3-Flash | AA 综合智能 57 / DeepSWE v1.1 63.4 / AutomationBench 48.8 | 智谱官方 + Artificial Analysis |
| GLM-5.4 | Loop Transformer；1M 上下文；新增视觉/视频/文件输入；官方称智能达 2-3T 级 | 智谱官方 |
| GPT-6.3 Astra | Terminal-Bench 4.1 **67.3%**；1.05M 上下文 / 128K 输出；原生音视频；24h 持久模式 | OpenAI 官方 + 量子位 |
| Claude Opus 5.5 | Terminal-Bench 4.1 **65.8%**；1M 上下文；输入 $4 / 输出 $20 | Anthropic 官方 + 量子位 |
| Claude Fable 5.2 | Terminal-Bench 4.1 **65.8%**；输入 $8 / 输出 $40 | Anthropic 官方 + 量子位 |
| Qwen4-Max | 新一代旗舰多模态：文本/图像/视频理解 + 深度思考；1M 上下文；最大输出 128K（思考 256K） | 阿里云官方 |
| Gemini 4 Neon | Terminal-Bench 4.1 **61.2%** | 量子位 |

**横向三点**：

1. **输出侧**：Qwen3.8-Flash（2.7 元）为地板价，GLM-5.3-Flash（2.8 元）紧随；GPT-6 Luna / Claude Haiku 5.5（≈3.5 元）；DeepSeek V4.1-Flash 空闲 4 元；国际旗舰 GPT-6.3 Astra 与 Claude Fable 5.2 同处 ≈280 元档。
2. **输入侧（重缓存负载）**：DeepSeek 命中价 0.02 元仍断层领先——约为 GPT-6 Luna（0.07 元）的 1/3.5、GLM-5.3-Flash（0.23 元）的 1/11.5，仍是 Agent 多轮 / 工具循环最优解。
3. **第三方托管**（OpenRouter 上的 DeepInfra 等）：Flash 档第三方普遍更便宜（输入 $0.08~0.14 vs 官方高峰 $0.30）；Pro 档官方空闲价仍无人能敌。

---

## 二、同厂商不同代际对比（2026-12 更新）

> 价格均为各代官方 API 标准价；美元按 ≈7 折算为人民币。跨代际比较看「同档位」的价格与能力变化。

### DeepSeek：Flash 代际迭代，Pro 涨价后企稳

| 代际 | 发布时间 | 代表模型 | 输出价（元/百万） | 关键变化 |
|---|---|---|---|---|
| V4-Flash 线 | 2026-07-31 正式版公测 | V4-Flash | 8/17–9/9：4.5 / 9.0 | Agent 能力大幅增强，适配 Codex |
| V4.1-Flash | 2026-09-10 | deepseek-flash | 4.0 / 8.0 | 换代；原生多模态视觉；TB2.1 90.6 / DeepSWE 74.2 |
| V4.1-Flash-1017 | 2026-10-17 | deepseek-flash | 不变 | HLE 42.6、Terminal-Bench 4.0 42.3、DeepSWE 77.0 |
| V4.1-Flash-1214 | 2026-12-14 | deepseek-flash | 不变 | TB4.1 61.1、OSWorld 83.3*、CUA 电脑操作 |
| V4-Pro 线 | 2026-05 → 08-17 → 09-10 | deepseek-v4-pro | 6.0 → 13.5 / 27.0 → 不变 | HLE 42.7（带工具 60.0）、TB2.1 87.9、DeepSWE 62.7 |

> 📌 DeepSeek V4.1-Flash 代际能力对比见上方「能力对比」图下半部分；1214 版在 Terminal-Bench 4.1 上达 61.1%。

### OpenAI：GPT-5.6 → GPT-6 → GPT-6.3，同档大幅降价后旗舰再上探

| 代际 | 代表模型 | 输入 / 输出（美元/百万） | 关键变化 |
|---|---|---|---|
| GPT-5.6 | Sol | 5 / 30 | 上一代；Luna≈1.4/8.4 元、Terra≈14/84 元（本文旧表） |
| GPT-6 | Sol | 2 / 10 | 同档价格大幅下调 |
| GPT-6 | Astra | 10 / 50（缓存 1.00） | 上一代旗舰 |
| GPT-6.2 | Sol | 2 / 10（缓存 0.20→0.10） | 缓存命中原价减半 |
| GPT-6.2 | Astra | 8 / 40（缓存 0.40） | 旗舰降价 20% |
| GPT-6.1 / GPT-6 | Terra / Luna | 1 / 5；0.10 / 0.50 | 视觉推理；高吞吐最低价档 |
| GPT-6.3 | Astra | 8 / 40（缓存 0.40） | 12/11 发布：原生音视频、24h 持久模式、TB4.1 67.3% |

> 上一代对照：GPT-5.6 Luna ≈8.4 元（7 月底刚降 80%）；GPT-5.6 Terra ≈84 元。

### Anthropic：5.5 代全面接棒，旗舰价格下探

| 档位 | 代际演进 | 输入 / 输出（美元/百万） | 关键变化 |
|---|---|---|---|
| Opus | 4.8 → 5 → 5.5 | 5/25 → 5/25 → 4/20 | 5.5 典型运行成本比 Opus 5 低约 40%；1M 上下文 |
| Sonnet | 5 → 5.5 | 2/10 → 2/10 | 5.5 快 30%，典型任务成本最多省 30% |
| Fable | 5 → 5.1 → 5.2 | 10/50 → 10/50 → 8/40 | 5.2 价格降 20%；缓存读 $0.20 |
| Haiku | 5.5 | 0.10/0.50 | 最快、最省档 |

> 上一代对照：Claude Opus 4.8 AA 综合智能 ≈57；Claude Fable 5 顶级难题档（V4-Pro 报道口径 ≈97%）。

### 智谱：GLM-5.4 首发 Loop Transformer + 视觉

| 代际 | 输入 / 输出（元/百万） | 关键变化 |
|---|---|---|
| GLM-5.1 | 6/24（<32K）、8/28（≥32K） | 上一代 |
| GLM-5.2 | 8/28 | 同价升级 |
| GLM-5.3 | 8/28 | 旗舰文本模型 |
| GLM-5.4 | 8/28（命中 2） | 首款 Loop Transformer；新增视觉理解；视频/游戏/3D/机械设计「泛 Coding」；1M 上下文 |
| GLM-5.3-Flash → FlashX | 0.8/2.8（命中 0.23）→ 2/7（命中 0.57） | 原生多模态；FlashX 更强、价格约 2.5 倍 |

### 阿里 Qwen：Qwen4-Max 接棒新一代旗舰

| 代际 | 代表模型 | 输入 / 输出（元/百万） | 关键变化 |
|---|---|---|---|
| Qwen3.8 | Qwen3.8-Max | 12 / 36（命中 1.5） | 2.4T MoE；1M 上下文；原生视觉；可自主编程十余天交付完整项目 |
| Qwen3.8 | Qwen3.8-Flash | 0.8 / 2.7（命中 0.1） | 最新多模态 Flash；1M 上下文；高并发低成本 |
| **Qwen4** | **Qwen4-Max** | **10 / 30（命中 0.5）** | 新一代旗舰多模态：文本生成 + 图片/视频理解 + 深度思考；1M（最大输入 991K / 输出 128K，思考 256K）；Batch 5 折 |

> Qwen3.8-Max 为上一代 2.4 万亿参数 MoE 旗舰，官方定位法律、金融、设计等专业长程任务；Qwen4-Max 价格更低（10/30 vs 12/36）且新增视频理解。

---

## 三、全版本价格对照（分模型 · 按时间线追加）

> 单位：元 / 百万 tokens，「空闲 / 高峰」；① 期为单一价，— = 未开放，④ 期为 2026-09-10 起现价。

### DeepSeek V4.1-Flash（原 V4-Flash 线；9/10 换代同价，12/14 再更新同价）

最小尺寸系列；**原生多模态视觉**（Pro 不支持）；1M 上下文 / 384K 最大输出 / 2500 并发；官方基准 Terminal-Bench 2.1 **90.6**、DeepSWE **74.2**、GPQA Diamond 90.9，同价位 Agent / 终端能力最强档。模型名用 `deepseek-flash`。

| 计费项 | ① 5 月平价 | ② 6 月底–8/16 | ③ 8/17–9/9 | ④ 9/10 起 | ④ vs ③ |
|---|---|---|---|---|---|
| 输入（缓存命中） | — | 0.02 / 0.04 | 0.05 / 0.10 | **0.02 / 0.04** | -60% |
| 输入（缓存未命中） | — | 1.0 / 2.0 | 1.5 / 3.0 | **1.0 / 2.0** | -33.3% |
| 输出 | — | 2.0 / 4.0 | 4.5 / 9.0 | **4.0 / 8.0** | -11.1% |
| 月度成本（90% 命中负载*） | — | ≈7.5 | ≈14.9 | **≈11.5** | -22.3% |

**12/14 更新 — DeepSeek-V4.1-Flash-1214：** 官方称通过**英伟达 GPU 与昇腾 950DT 联合训练**迭代，网页端 / App / API 同步；**API 调用方式与价格不变，仍用 `deepseek-flash`**，权重开源（Hugging Face、魔搭，据爱范儿）。规格同 V4.1-Flash（兼容 OpenAI 与 Anthropic API；并发 2500，为 Pro 的 5 倍）。

- **能力（官方，对比 1017 版）**：Terminal-Bench 4.1 **61.1**；Terminal-Bench Science 0.1 46.5；SWE-sweep **13.1**；OSWorld V2.1 **83.3***（*官方无网 82 题子集）；THU-ResearchMath 65.7（清华 65 题研究级数学私有集）。coding agent 分数经 Claude Code 框架测得；爱范儿报道 Terminal-Bench 4.1 从 38.9 升至 61.1（仅比 GPT-6.2 Sol 低 0.4 个百分点）。
- **效率**：官方称总输出长度与前代相近，靠并行工具调用减少等待工具返回的次数与时间；爱范儿报道 DeepSWE v1.1 用 Low 推理约 14 分钟追平旧模型 Max 的 48 分钟（−70%），Terminal-Bench 4.1 同为 Max 从 88 缩至 58 分钟。
- **Computer Use（CUA）**：重点强化长程复杂任务的自主电脑操作——授权并给明确指令后，可在后台操作电脑、读取屏幕完成系列操作；可在 **DeepSeek Harness、Codex、Claude Code、OpenCode** 等框架调用，适配 **DSH CUA / Trycua / Codex CUA** 等后端（见官方「自动电脑操作」指南）。爱范儿案例：比价加购、按简历投递、跨 Blender + Photoshop 建模出海报、给 PPT 换主题加动画。
- **配置**：DSH 0.3.0-rc2 在「插件 → 内置插件配置」开启「自动电脑操作」；macOS 需辅助功能 + 屏幕录制权限，支持 macOS 14+ / Windows 11 x64（暂不支持 WSL）；Codex 配置新版模型后调用 `@computer`（爱范儿）。
- **项目构建与自我改进**：官方称少量提示与素材从零构建完整项目（含 3D 建模与视频动态场景重建）的能力持续提升，自我训练所需的算子编写、基础设施与框架设计也增强；爱范儿提到的内部评测集为 Internal-RSI-Infra-Bench、Internal-Ascend-Kernel-Bench，许愿式编程示例有 Three.js + GLSL 金属鹈鹕、机械手解魔方、纯代码天坛与广州塔。
- **昇腾生态（爱范儿报道）**：9/30 开源 TileLang / DeepGEMM / FlashMLA / DeepEP；12/1 开源生产级推理代码 DeepInfer，昇腾 950DT 承接 V4.1-Flash 线上流量（平均输入 ~9.8 万 Token：首字时延中位 277ms、输出 138 token/s）；MiniMax M4、Kimi K3.1 Pro、中国电信星辰 Xing4.1-Preview 等已适配，昇腾已支撑 40+ 头部模型原生预训练。

### DeepSeek V4-Pro（旗舰推理档）

深度推理与 Agent 旗舰；HLE 42.7（带工具 60.0）、Terminal-Bench 2.1 87.9、DeepSWE 62.7；**不支持图像理解**；并发 500。9/10 官方宣布 9/14 后继续服务、计费不变。

| 计费项 | ① 5 月平价 | ② 6 月底–8/16 | ③ 8/17–9/9 | ④ 9/10 起 | ④ vs ① |
|---|---|---|---|---|---|
| 输入（缓存命中） | 0.025 | 0.025 / 0.05 | 0.15 / 0.30 | 0.15 / 0.30 | 6 倍 |
| 输入（缓存未命中） | 3.0 | 3.0 / 6.0 | 4.5 / 9.0 | 4.5 / 9.0 | 1.5 倍 |
| 输出 | 6.0 | 6.0 / 12.0 | 13.5 / 27.0 | 13.5 / 27.0 | 2.25 倍 |
| 月度成本（90% 命中负载*） | ≈21.7 | ≈21.7 | ≈44.6 | ≈44.6 | ≈2 倍 |

### GLM-5.3-Flash / FlashX（智谱 · 对比参照）

GLM-5.3-Flash / FlashX 为 GLM-5 系列首个原生多模态模型：总参数量 320B、每次仅激活 18B；稀疏注意力 + 线性注意力混合架构（注意力计算量降至约 1/3、KV Cache 占用降约 4.4 倍）；原生多模态、1M 上下文；**MIT 开源可自托管**（SGLang / vLLM / TokenSpeed）；匿名测试期（Ox Alpha「牛来」）真实流量全部跑在国产 AI 芯片。

| 计费项 | GLM-5.3-Flash（2026-12 官价） | 发布时（8/26） | GLM-5.3-FlashX |
|---|---|---|---|
| 输入（缓存命中） | 0.23 | 0.21 | 0.57 |
| 输入（缓存未命中） | 0.8 | 1.05 | 2 |
| 输出 | 2.8 | 3.5 | 7 |

> *月度成本口径：输入 3000 万 token、缓存命中率 90%、输出 200 万 token/月，按各期空闲价计（① 期为平价）。Flash ① 期（5 月）正式 API 尚未公测，故无该期价格。

### 口径与换算备忘

- **峰谷规则**：高峰 = 北京时间**周一至周五（不含中国法定节假日）** 9:00–12:00、14:00–18:00；其余时段（含**周末及中国法定节假日全天**）为空闲价，空闲价 = 高峰价的一半。计费时钟只有一个，全球调用方同一时刻价格状态一致。
- **涨幅口径**：刷屏的「涨 12 倍」特指 V4-Pro 缓存命中档 **高峰价 ÷ 5 月平铺价**（0.30 ÷ 0.025）；按 7 月已含峰谷的旧价最高 6 倍——两个口径都对，媒体混用了基准。反直觉规律：**缓存命中率越高，涨幅越大**（命中率 40% 约涨 1.7 倍，90% 约涨 2.1 倍）。
- **「60 倍价差」重算**：原按 V4-Pro 旧输出价 6 元对 Claude Fable 5 的约 360 元算得；8/17 新价后重算为**空闲约 27 倍、高峰约 13 倍**。性能对标结论（≈97%、DeepSWE 跃升）仍有效，价格倍数须用最新价表重算。
- **关键换算**：命中价 = 未命中价的 1/50（9/10 起恢复，8/17–9/9 曾为 1/30）；输出 = 未命中输入的 3 倍（Flash 9/10 起为 4 倍）；高峰 = 空闲 × 2；Pro 是 Flash 的 3.4（输出）～7.5 倍（命中档）；美元按官方价折算：Flash ≈**6.67**、Pro ≈**6.82** 元/美元（粗算按 ≈7 元）。

---

## 四、厂商官网 / API 购买地址

| 厂商 | 最新模型 | 输出价（元/百万） | 官网 / 购买地址 |
|---|---|---|---|
| DeepSeek | V4.1-Flash-1214 / V4-Pro-0813 | 4.0 / 13.5（空闲） | [platform.deepseek.com](https://platform.deepseek.com)（API 平台） |
| 智谱 | GLM-5.4 / GLM-5.3-Flash / FlashX | 28 / 2.8 / 7 | [open.bigmodel.cn](https://open.bigmodel.cn)（开放平台）· 国际站 [z.ai](https://z.ai) |
| OpenAI | GPT-6.3 Astra / Sol / Terra / Luna | ≈280 / ≈70 / ≈35 / ≈3.5 | [platform.openai.com](https://platform.openai.com)（API 平台） |
| Anthropic | Opus 5.5 / Sonnet 5.5 / Fable 5.2 | ≈140 / ≈70 / ≈280 | [console.anthropic.com](https://console.anthropic.com)（Console） |
| 阿里云 | Qwen4-Max / Qwen3.8-Flash | 30 / 2.7 | [bailian.console.aliyun.com](https://bailian.console.aliyun.com)（百炼） |

> 开源自托管入口：GLM-5.3-Flash 权重发布于 [huggingface.co/zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)（MIT License）。

---

## 五、落地建议（按最新事实）

1. **错峰跑批**：非实时任务挪到 18:00 后；**周末及中国法定节假日全天都是空闲价**（峰窗仅工作日 7 小时），周末跑批最划算。
2. **保缓存命中率**：固定 System Prompt / 工具定义放上下文最前，命中价 0.02 元几乎免费，是抵消涨价最有效手段。
3. **能用 Flash 就不用 Pro**：Pro 是 Flash 的 3.4～7.5 倍；Flash 已**原生支持视觉**、Agent / 终端基准反超 Pro，默认档位放 Flash。
4. **多模态任务**：走 V4.1-Flash（官方 API，`deepseek-flash`）、GLM-5.4（视觉+泛 Coding）或 GLM-5.3-Flash（可自托管、开源）。
5. **迁移提示**：旧模型名 `deepseek-v4-flash` / `deepseek-v4-flash-vision-exp` 已下线但自动路由到 V4.1-Flash，建议尽快改为 `deepseek-flash`。
6. **美区团队占时区便宜，欧区上午撞高峰**：美国（东西岸）整个工作时段都落在空闲区；欧洲团队上午正好是高峰，批量任务应挪到下午或晚上。
7. **需要操作电脑的 Agent 任务**：V4.1-Flash-1214 已支持 CUA（macOS 14+ / Windows 11 x64，需授权辅助功能 + 屏幕录制）；DSH 0.3.0-rc2 开「自动电脑操作」或 Codex 用 `@computer`，价格仍按现价计。
8. **国际旗舰选型**：编码 / 视觉设计 / 长程任务看 GPT-6.3 Astra（TB4.1 67.3%，$8/$40），Agent 编码看 Claude Opus 5.5（TB4.1 65.8%，$4/$20）；低成本大批量用 GPT-6 Luna（$0.10/$0.50）或 GLM-5.3-Flash（0.8/2.8 元）。

**海外团队高峰时段速查（2026 年夏令时）：**

| 团队所在地 | 时区 | 本地高峰时段 | 9-18 工作时段撞峰 |
|---|---|---|---|
| 北京 | UTC+8 | 9:00–12:00、14:00–18:00（工作日） | 7 小时 |
| 东京/首尔 | UTC+9 | 10:00–13:00、15:00–19:00 | 6 小时 |
| 印度 | UTC+5:30 | 6:30–9:30、11:30–15:30 | 4.5 小时 |
| 柏林/巴黎 | UTC+2 (CEST) | 3:00–6:00、8:00–12:00 | 3 小时（上午） |
| 伦敦 | UTC+1 (BST) | 2:00–5:00、7:00–11:00 | 2 小时（上午） |
| 纽约 | UTC-4 (EDT) | 前日 21:00–0:00、2:00–6:00 | 0 小时 ✅ |
| 旧金山 | UTC-7 (PDT) | 前日 18:00–21:00、23:00–3:00 | 0 小时 ✅ |

> ⚠️ 冬令时注意：北半球 10 月底后欧美进入冬令时，各时区换算相差 1 小时，峰窗整体错位；上表仅适用于 2026 年夏令时。**当前（12 月，冬令时）**：柏林/巴黎 UTC+1 → 2:00–5:00、7:00–11:00（撞峰 2h）；伦敦 UTC+0 → 1:00–4:00、6:00–10:00（撞峰 1h）；纽约 UTC-5、旧金山 UTC-8 仍为 0h。

---

## 六、按任务选模型：性价比决策图

> 按 2026-12-15 最新价格；没有「最好的模型」，只有「最合适的选择」。

| 任务类型 | 推荐模型 | 价格参考 | 理由 |
|---|---|---|---|
| 批量/离线（夜间跑批、数据清洗） | **GLM-5.3-Flash / V4.1-Flash 空闲时段** | 2.8 / 4 元/百万输出 | 谷价低；夜间 + 周末省 50% |
| 高频实时对话（客服、聊天机器人） | **V4.1-Flash / GPT-6 Luna / Qwen3.8-Flash** | 8（高峰）/ ≈3.5 / 2.7 元 | 2500 并发；低延迟高吞吐 |
| Agent 多轮（编码助手、工具调用） | **V4.1-Flash + 高缓存命中** | 命中输入仅 0.02 元 | 固定前缀 → 命中率 60%+，输入几乎免费；Agent 基准同价位第一 |
| 视觉/多模态（看图、界面操作） | **V4.1-Flash / GLM-5.4 / Qwen4-Max** | 4 / 28 / 30 元 | 均原生多模态；12/14 起 Flash 支持授权后电脑操作（CUA）；Qwen4-Max 支持视频理解 |
| 复杂推理/长文档（分析、总结、结构化） | **V4-Pro 空闲时段** | 13.5 元/百万输出 | HLE 42.7（带工具 60.0），约为 Fable 5 报道性能的 97%，价格仅 1/26 |
| 高质量编码/深度研究（关键场景不差钱） | **GPT-6.3 Astra / Claude Opus 5.5 / Fable 5.2** | ≈280 / ≈140 / ≈280 元 | 能力天花板；GPT-6.3 Astra TB4.1 67.3% 居首，Opus 5.5 性价比更高 |

**核心原则：**

1. **能错峰就错峰**——非实时任务挪到 18:00 后、周末或法定节假日，成本直接减半。
2. **能缓存就缓存**——固定 System Prompt / 工具定义，命中率决定 Agent 成本。
3. **能不 Pro 就不 Pro**——Pro 是 Flash 的 3.4～7.5 倍，日常任务 Flash 够用（且支持视觉）。
4. **贵模型只干贵活**——把旗舰模型留给真正需要能力天花板的场景。

---

## 七、事件时间线（按日期）

| 日期 | 事件 |
|---|---|
| 2026-04 | DeepSeek V4 预览版发布：Pro / Flash 双线，限时 2.5 折 |
| 2026-05 | V4-Pro 限时折扣转为永久价（输入 ¥3 / 输出 ¥6） |
| 2026-06 底 | 引入峰谷定价：北京时间工作日 9:00–12:00、14:00–18:00 高峰翻倍 |
| 2026-07-31 | V4-Flash 正式版 API 公测（Agent 能力大幅增强，适配 Codex） |
| 2026-08-06 | 公告「整体上调，预计涨幅较大」 |
| 2026-08-13 | 官宣调价方案 + V4-Pro 正式版转正（思考强度 low/high/max、原生 Responses API） |
| **2026-08-17** | **新价生效**：Pro 命中档最高 6 倍、Flash 最高 2.5 倍 |
| 2026-08-21 | V4-Flash-Vision-Exp 多模态实验模型上线（多模态 Agent 接近 Opus-4.8） |
| 2026-08-26 | 智谱发布并开源 GLM-5.3-Flash（匿名模型 Ox Alpha「牛来」掉马）；输出价 3.5 元，**输出地板价易主** |
| 2026-09-09 | DeepSeek 公告 Flash 系列降价（最高降幅 60%） |
| **2026-09-10** | **Flash 新价 12:00 生效 + V4.1-Flash 换代发布**（模型名 `deepseek-flash`、原生多模态）；V4-Pro 官宣 9/14 后继续服务 |
| 2026-09-15 | 本文 v3.0 结构重组（横评排序、价格史分模型、时间线按日期） |
| 2026-09-22 | Anthropic 发布 **Claude Opus 5.5**（$4/$20，比 Opus 5 省约 40%）；Sonnet 5.5 于 9/28 发布 |
| 2026-09-30 | DeepSeek 向昇腾开源 AI 基础设施（TileLang / DeepGEMM / FlashMLA / DeepEP） |
| 2026-10-17 | DeepSeek-V4.1-Flash 升级 **1017 版**（Terminal-Bench 4.0 42.3 / DeepSWE v1.1 77.0 等，价格不变）；开放自研搜索 API |
| 2026-11-13 | 开放「全家桶应用 API」：联网搜索、文件输入、阅读链接、语音与安全能力；Search / Fetch / OCR / ASR / TTS 可独立调用 |
| 2026-12-01 | DeepSeek 开源生产级推理代码 DeepInfer；昇腾 950DT 承接 V4.1-Flash 线上流量 |
| 2026-12-11 | OpenAI 发布 **GPT-6.3 Astra**（$8/$40，原生音视频，24h 持久模式，TB4.1 67.3%）；GPT-6.2 Sol 为 $2/$10 |
| 2026-12-14 | **DeepSeek-V4.1-Flash-1214 发布**：英伟达 + 昇腾 950DT 联合训练，支持 CUA 电脑操作，价格不变 |
| 2026-12（官网） | 阿里云上线 **Qwen4-Max**（10/30，1M，多模态旗舰）与 **Qwen3.8-Flash**（0.8/2.7）；上一代 Qwen3.8-Max 12/36 |
| 2026-12-15 | 本文 v3.2 → v3.9 更新（校准 1214 数据、口径勘误、同步 GLM-5.4 / Claude 5.5 / GPT-6.3 Astra / Qwen4-Max；恢复排序交互并更新图表） |

---

## 数据来源

- DeepSeek 官方定价页（[api-docs.deepseek.com/quick_start/pricing](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)）、更新日志（[api-docs.deepseek.com/zh-cn/updates](https://api-docs.deepseek.com/zh-cn/updates)）、官方「自动电脑操作」指南（[guides/computer_use](https://api-docs.deepseek.com/zh-cn/guides/computer_use/)）
- DeepSeek 9/9 开放平台调价公告（界面新闻 / 澎湃 / 新浪报道）；新浪财经、Reuters、Pandaily 报道；ofox.io、aireiter.com 逐档价格核对
- 智谱官方文档（[GLM-5.4](https://docs.bigmodel.cn/cn/guide/models/glm-5.4)、[GLM-5.3-Flash/FlashX](https://docs.bigmodel.cn/cn/guide/models/vlm/glm-5.3-flash)、[API 定价](https://docs.bigmodel.cn/cn/guide/start/pricing)）；Hugging Face（[zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)）
- Anthropic 官方定价与模型页（[claude.com/pricing](https://claude.com/pricing)、[Claude Opus](https://www.anthropic.com/claude/opus)、[Claude Sonnet](https://www.anthropic.com/claude/sonnet)）
- OpenAI GPT-6.3 Astra 发布与定价（[learn.chatgpt.com](https://learn.chatgpt.com/)、[opentools.ai GPT-6 系列说明](https://opentools.ai/news/gpt-6-models-explained-astra-sol-terra-luna)）；量子位《GPT-6.3 Astra 发布！打通原生音视频，24 小时持续思考》（2026-12-13）
- 阿里云千问 [Qwen4-Max](https://www.qianwenai.com/models/qwen4-max)、[Qwen3.8-Flash](https://www.qianwenai.com/models/qwen3.8-flash)、[Qwen3.8-Max](https://www.qianwenai.com/models/qwen3.8-max) 模型页
- Artificial Analysis 综合智能指数；微信公众号《GLM-5.3 Flash 来了！比 DeepSeek 更强、更便宜》；微信公众号「爱范儿」《实测 DeepSeek 大更新：华为昇腾联调，「大肥鱼」也能控电脑》；DeepSeek 更新日志 12/14 条与 [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) 权重页
