---
{
  "adapter": {
    "client_version": "3.8.00",
    "id": "markji",
    "profile": "plana-markji"
  },
  "artifact_set_sha256": "6f1d96b344ff9dc412bd264a5cc5d33ad71f880ee266f4016e2fbe463a4981c8",
  "candidate_sha256": "ba0bda3a965838f04cba13a21f890a3cf9519b44d09649a9da25895eaeff37b7",
  "cards": [
    {
      "content_sha256": "2e0d65ccdeb50b5372698b0a719e2fc67f4b03b1fbbb68cbe6e4e02306b6f635",
      "content_summary": "B：W4a-U1 第 0 张总览地图卡，一屏拉起前缀缓存主线骨架。",
      "dependency_content_sha256": {},
      "depends_on": [],
      "fact_status": "verified",
      "identity": {
        "assessment": "mechanism",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "kind": "evergreen"
        },
        "recall_target": "用五步主线串起sglang前缀树复用保护淘汰与vllm对照"
      },
      "layer": "mechanism",
      "lifecycle": "active",
      "logical_id": "mc-21c13a7ee6fcecf9732572d4",
      "misconception_of": null,
      "priority": 4,
      "quality": "B",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "content_sha256": "0989b072c7e14bc7fe77882d45c3e9e2bb21cb37e165bf0a3797d284250ad13a",
      "content_summary": "A理由：面试常考前缀缓存失效边界，防止误以为位置和 token ID 相同就能跳位复用。",
      "dependency_content_sha256": {},
      "depends_on": [],
      "fact_status": "verified",
      "identity": {
        "assessment": "mechanism",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "kind": "evergreen"
        },
        "recall_target": "解释因果注意力下首次分叉后为何相同token位置也不能复用kv"
      },
      "layer": "atomic",
      "lifecycle": "active",
      "logical_id": "mc-e4e64c2e2eb3aa36b021ff95",
      "misconception_of": null,
      "priority": 5,
      "quality": "A",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "content_sha256": "d33b10a189c21bc5c7173b56861342340a32366a0e185ccd8f37c91752828f85",
      "content_summary": "A理由：厘清共享前缀生命周期与回收时机，避免把引用归零等同于立刻释放。",
      "dependency_content_sha256": {},
      "depends_on": [],
      "fact_status": "verified",
      "identity": {
        "assessment": "mechanism",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "commit": "29481685462732237d80d86076d6563e1f658102",
          "kind": "snapshot",
          "product": "sglang",
          "version": "0.5.17"
        },
        "recall_target": "判断共享前缀在并发请求先后结束后的引用保护与驻留条件"
      },
      "layer": "mechanism",
      "lifecycle": "active",
      "logical_id": "mc-b11bae0996a26e8953821731",
      "misconception_of": null,
      "priority": 5,
      "quality": "A",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "content_sha256": "c5efbfe5dd138b6c61246e73bb1a763b99b7b69281f55760e9fdb605758b7a7c",
      "content_summary": "A理由：抓住压缩前缀树两个反直觉工程细节（末页在内节点、整叶多页回收），答透 SGLang 淘汰机制。",
      "dependency_content_sha256": {},
      "depends_on": [],
      "fact_status": "verified",
      "identity": {
        "assessment": "mechanism",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "commit": "29481685462732237d80d86076d6563e1f658102",
          "kind": "snapshot",
          "product": "sglang",
          "version": "0.5.17"
        },
        "recall_target": "解释sglang无引用叶子lru淘汰与压缩节点整叶回收"
      },
      "layer": "mechanism",
      "lifecycle": "active",
      "logical_id": "mc-0d9cd9819deb4ea51078d486",
      "misconception_of": null,
      "priority": 5,
      "quality": "A",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "content_sha256": "f8a1673fb6ed37be25a4c04614b4f75604a4287f812e77740d74f19befe87172",
      "content_summary": "A理由：面试高频横向对比题，用具体分叉位说清粒度差异与链式块哈希防错机制。",
      "dependency_content_sha256": {},
      "depends_on": [],
      "fact_status": "verified",
      "identity": {
        "assessment": "mechanism",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "commit": "568afb3a13806beb53bb2e6bd518269357b237c0",
          "kind": "snapshot",
          "product": "vllm",
          "version": "0.26.0"
        },
        "recall_target": "对比sglang每页1token与vllm每块16token在分叉时的复用边界与链式哈希"
      },
      "layer": "mechanism",
      "lifecycle": "active",
      "logical_id": "mc-e4904ee8602352401a274050",
      "misconception_of": null,
      "priority": 5,
      "quality": "A",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "content_sha256": "c3699ff627178e604f62223793124c4bb3af42dc40aad88c98e04b1b84eb315c",
      "content_summary": "B：拆开“参数粒度”和“索引/回收结构”两层，应对面试官追问“调成同粒度还差啥”。",
      "dependency_content_sha256": {},
      "depends_on": [],
      "fact_status": "verified",
      "identity": {
        "assessment": "discrimination",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "commit": "29481685462732237d80d86076d6563e1f658102",
          "kind": "snapshot",
          "product": "sglang",
          "version": "0.5.17"
        },
        "recall_target": "区分同粒度16下sglang前缀树与vllm块哈希的数据结构与回收顺序"
      },
      "layer": "atomic",
      "lifecycle": "active",
      "logical_id": "mc-a0fa6b9bb59d8c132530b032",
      "misconception_of": null,
      "priority": 4,
      "quality": "B",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "content_sha256": "33821d60a934fc721e5a4b97642a3f7bb613e1b637487d1d704ba94ab78c3996",
      "content_summary": "A理由：覆盖缓存感知路由（cache-aware routing）核心权衡与线上实测口径。",
      "dependency_content_sha256": {},
      "depends_on": [],
      "fact_status": "verified",
      "identity": {
        "assessment": "mechanism",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "kind": "evergreen"
        },
        "recall_target": "权衡前缀缓存命中排队与空闲实例全量prefill并设计受控ttft复测"
      },
      "layer": "mechanism",
      "lifecycle": "active",
      "logical_id": "mc-c72ec0465baa5454843f16ed",
      "misconception_of": null,
      "priority": 5,
      "quality": "A",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "content_sha256": "78f95f8508a2b0f16880279d6e49808c3b97ff1276e31bb3fe2395a16439a1bf",
      "content_summary": "B：把 W4a-U1 追剧主线与路由权衡串成 60–90 秒面试口述稿。",
      "dependency_content_sha256": {
        "mc-0d9cd9819deb4ea51078d486": "c5efbfe5dd138b6c61246e73bb1a763b99b7b69281f55760e9fdb605758b7a7c",
        "mc-b11bae0996a26e8953821731": "d33b10a189c21bc5c7173b56861342340a32366a0e185ccd8f37c91752828f85",
        "mc-c72ec0465baa5454843f16ed": "33821d60a934fc721e5a4b97642a3f7bb613e1b637487d1d704ba94ab78c3996",
        "mc-e4904ee8602352401a274050": "f8a1673fb6ed37be25a4c04614b4f75604a4287f812e77740d74f19befe87172",
        "mc-e4e64c2e2eb3aa36b021ff95": "0989b072c7e14bc7fe77882d45c3e9e2bb21cb37e165bf0a3797d284250ad13a"
      },
      "depends_on": [
        "mc-0d9cd9819deb4ea51078d486",
        "mc-b11bae0996a26e8953821731",
        "mc-c72ec0465baa5454843f16ed",
        "mc-e4904ee8602352401a274050",
        "mc-e4e64c2e2eb3aa36b021ff95"
      ],
      "fact_status": "verified",
      "identity": {
        "assessment": "oral",
        "domain": "llm-inference-prefix-cache",
        "fact_scope": {
          "commit": "29481685462732237d80d86076d6563e1f658102",
          "kind": "snapshot",
          "product": "sglang",
          "version": "0.5.17"
        },
        "recall_target": "向面试官60到90秒串讲radixattention前缀复用淘汰与vllm对照"
      },
      "layer": "oral",
      "lifecycle": "active",
      "logical_id": "mc-0bf112d536d5284b74b384b8",
      "misconception_of": null,
      "priority": 3,
      "quality": "B",
      "source_ids": [
        "w4a-map",
        "w4a-u1-log"
      ],
      "successor_to": null,
      "template_id": "oral",
      "template_version": "1.1.0"
    }
  ],
  "managed_body_sha256": "fad4204979e493f9783841b9a20d70fce9c86a29aac57d233a4655a797b56670",
  "manifest_payload_sha256": "932e116d596ddafadbdc38f6ba76ee97032d5d5575da6b177e1bf09ea5fea53f",
  "schema": "memo-cards.artifact/v2",
  "sidecars": [
    {
      "byte_size": 13103,
      "columns": [
        "问题",
        "答案",
        "锚点",
        "来源"
      ],
      "kind": "markji-import-xlsx",
      "path": "推理框架/cards/2026-11-23-W4a-U1-RadixAttention与前缀缓存-technical-qa.xlsx",
      "row_count": 7,
      "rows": [
        {
          "content_sha256": "2e0d65ccdeb50b5372698b0a719e2fc67f4b03b1fbbb68cbe6e4e02306b6f635",
          "logical_id": "mc-21c13a7ee6fcecf9732572d4",
          "row_sha256": "e117206a82efe9958683946b770665eba87c3b186adf8a9996e70f266e3e503d"
        },
        {
          "content_sha256": "0989b072c7e14bc7fe77882d45c3e9e2bb21cb37e165bf0a3797d284250ad13a",
          "logical_id": "mc-e4e64c2e2eb3aa36b021ff95",
          "row_sha256": "8593c90d0c102df36524abde639aceab141dfffa8663f9c50cc5f9160a381578"
        },
        {
          "content_sha256": "d33b10a189c21bc5c7173b56861342340a32366a0e185ccd8f37c91752828f85",
          "logical_id": "mc-b11bae0996a26e8953821731",
          "row_sha256": "aaf4bd5308143e45a6f6b3f90dbe1df914992c222dcb687c37bd23ba6c2d8f10"
        },
        {
          "content_sha256": "c5efbfe5dd138b6c61246e73bb1a763b99b7b69281f55760e9fdb605758b7a7c",
          "logical_id": "mc-0d9cd9819deb4ea51078d486",
          "row_sha256": "5960d8b06a4b86416575f95805d83a7463ba51bc936c1eb07f8ed8cadb95f34f"
        },
        {
          "content_sha256": "f8a1673fb6ed37be25a4c04614b4f75604a4287f812e77740d74f19befe87172",
          "logical_id": "mc-e4904ee8602352401a274050",
          "row_sha256": "77e63f75a61b375f3ab43189a9d6e1ce566fe0458c5101c7a79251b418472212"
        },
        {
          "content_sha256": "c3699ff627178e604f62223793124c4bb3af42dc40aad88c98e04b1b84eb315c",
          "logical_id": "mc-a0fa6b9bb59d8c132530b032",
          "row_sha256": "7a51e59f5d4e210e5873be42553561db830478c43235f5180bd02250d38fad85"
        },
        {
          "content_sha256": "33821d60a934fc721e5a4b97642a3f7bb613e1b637487d1d704ba94ab78c3996",
          "logical_id": "mc-c72ec0465baa5454843f16ed",
          "row_sha256": "187924f54a7910f0dd1a2f2c8a911d4889bdd4943d39e1a2cd5e90b39129f8c2"
        }
      ],
      "sha256": "7268755407d945d016ddda561fc33e87c329599b3f2f229e6a0d122b37f3f8a2",
      "sheet_name": "cards",
      "table_sha256": "45659928e280ea654c5b313b7156fb29bf339b05803de76884530d195368e880",
      "template_id": "technical-qa",
      "template_version": "1.1.0"
    },
    {
      "byte_size": 4233,
      "columns": [
        "问题",
        "参考回答",
        "评分锚点",
        "来源"
      ],
      "kind": "markji-import-xlsx",
      "path": "推理框架/cards/2026-11-23-W4a-U1-RadixAttention与前缀缓存-oral.xlsx",
      "row_count": 1,
      "rows": [
        {
          "content_sha256": "78f95f8508a2b0f16880279d6e49808c3b97ff1276e31bb3fe2395a16439a1bf",
          "logical_id": "mc-0bf112d536d5284b74b384b8",
          "row_sha256": "7ab9d394d2b89735aa5a164f013d2ca0fc7f67384ee889a74b5410fcfe9a744c"
        }
      ],
      "sha256": "7dfddf21651d108c1dc63265a834f7a7dd3cf595f563b8a42b5b9c083ce387ee",
      "sheet_name": "cards",
      "table_sha256": "d3b0cbd4fa1af3ba80c5cf94f6c8e610202251aebcae72d0da681e9dc2b2bb3b",
      "template_id": "oral",
      "template_version": "1.1.0"
    }
  ],
  "source_fingerprint": "3c9b753b0a54570a78bb452d6ca4cbfb2f7901de1a57eb38060f13597a44b30f",
  "sources": [
    {
      "collection": "review-maps",
      "id": "w4a-map",
      "path": "计划/复习地图/W4a-SGLang与推测解码.md",
      "sha256": "7bee61fa421a070560eb9f40bf95773b264e616975e766c6b49e574ee6994a80",
      "summary": "W4a 一页折叠回忆地图（U1 骨架）。"
    },
    {
      "collection": "inference-study-logs",
      "id": "w4a-u1-log",
      "path": "推理框架/log/2026-11-23-W4a-U1-RadixAttention与前缀缓存.md",
      "sha256": "bcb1d9adc33f61be1f8f747004d709aac9d76e13901dcde4ae65dd8f7c5f8ae9",
      "summary": "W4a 单元一结构化学习记录：前缀分叉、保护引用、叶子淘汰与 vLLM 块哈希对照。"
    }
  ],
  "target_collection": "inference-cards",
  "template_registry_sha256": "358d0b6e1ee30ee06c0ae9636266ddafad6f2e81494f6d8975d68448e190996c",
  "template_registry_version": "1.1.0"
}
---
# Markji 表格导入卡片

> Markdown 保留受管元数据与模板定义；卡片数据请使用下列按模板拆分的 XLSX 文件导入。

## 技术问答卡

模板 `technical-qa@1.1.0`：

```text
[P#H1#{{问题}}]
---
{{答案}}
💡 [T#B,!36b59d#{{锚点}}]
📍 [T#!939393#{{来源}}]
```

导入文件：[2026-11-23-W4a-U1-RadixAttention与前缀缓存-technical-qa.xlsx](2026-11-23-W4a-U1-RadixAttention与前缀缓存-technical-qa.xlsx)（7 张卡）

## 综合口述卡

模板 `oral@1.1.0`：

```text
[P#H1#{{问题}}]
---
{{参考回答}}
💡 [T#B,!36b59d#{{评分锚点}}]
📍 [T#!939393#{{来源}}]
```

导入文件：[2026-11-23-W4a-U1-RadixAttention与前缀缓存-oral.xlsx](2026-11-23-W4a-U1-RadixAttention与前缀缓存-oral.xlsx)（1 张卡）
