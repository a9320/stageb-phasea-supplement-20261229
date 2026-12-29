# CHUNKS_MANIFEST · givegpt.rar · base64 分块（4 块）

**目标文件**：`givegpt.rar`，22800 字节，SHA-256 `465b7cface5be0ec0ebb33dea26ae10370d5dc821906e0a4ec475b986806385a`。
**拼法**：按 part01 → part04 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 30400 个字符的 base64 串；`base64.b64decode(...)` 后应为 22800 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `68c127dcae347232cc3158ae1360f2624cc1c301422e9c403329a73ca41da1f7` | 6000 | `48809decaf0c478a929e5ffa5dba632a4565e1dd85f2de98d92d1380d434a29c` |
| `part02.txt` | 8000 | `ff24875d9888009eee3fccaaed5a5ef02577e352a9336d5a30b16cc2ff0c6af9` | 6000 | `7b0efd247d5c8928dbbe596eecf7e26f112991984798d4f9f94fbb12b8e54acd` |
| `part03.txt` | 8000 | `2cd792e4c8adf6ac95cf5988259f47bb63e58bf4c59fccca4e8dbf7282c049cf` | 6000 | `3105f96c58ba7ad40db7e716d851dcd76f80b869b2c5fa5c85050ef38aef444e` |
| `part04.txt` | 6400 | `a4c0a6f39410bf6cf981a1bf7c38b3f8b9f69797d44fe0ba89a36000fc0071f8` | 4800 | `e5e4f30cd17973b4f1ccae7778366788b997718c33fe1fb61d84880fbd4552a2` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "68c127dcae347232cc3158ae1360f2624cc1c301422e9c403329a73ca41da1f7", "decoded_bytes": 6000, "decoded_sha256": "48809decaf0c478a929e5ffa5dba632a4565e1dd85f2de98d92d1380d434a29c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "ff24875d9888009eee3fccaaed5a5ef02577e352a9336d5a30b16cc2ff0c6af9", "decoded_bytes": 6000, "decoded_sha256": "7b0efd247d5c8928dbbe596eecf7e26f112991984798d4f9f94fbb12b8e54acd"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "2cd792e4c8adf6ac95cf5988259f47bb63e58bf4c59fccca4e8dbf7282c049cf", "decoded_bytes": 6000, "decoded_sha256": "3105f96c58ba7ad40db7e716d851dcd76f80b869b2c5fa5c85050ef38aef444e"}, {"part": "part04.txt", "chars": 6400, "text_sha256": "a4c0a6f39410bf6cf981a1bf7c38b3f8b9f69797d44fe0ba89a36000fc0071f8", "decoded_bytes": 4800, "decoded_sha256": "e5e4f30cd17973b4f1ccae7778366788b997718c33fe1fb61d84880fbd4552a2"}]
```

