# some_tips
各個使用電腦中遇到的問題

```
進網址突然遇到 "請解除封鎖 challenges.cloudflare.com 以繼續。"
```
這時候你需要做以下步驟     
1. 用系統管理員身份打開記事本
2. `C:\Windows\System32\drivers\etc\hosts` 打開此連結檔案
3. 看裡面有沒有禁用的網址 有的話 # 掉
4. 如果沒有也沒關係
5. 打開 `CMD`
6. 輸入 `ipconfig /flushdns` 即可


------ 


```
ERROR: Exception in ASGI application
```
pip install "pydantic==2.10.6"

------

```
ImportError: cannot import name ‘LlamaFlashAttention2‘ from ‘transformers.models.llama.modeling_llam
```
pip install "transformers==4.47.1"
