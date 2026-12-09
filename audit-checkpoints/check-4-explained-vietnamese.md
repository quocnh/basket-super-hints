# Check 4 — The Disagreement Audit, in plain language

## In one sentence (English)
Two simple ways of picking the best item sometimes disagree. Check 4 asks: how often do they pick a *different* #1, and when they do, is one of them wrong? If they almost always agree, we don't need the LLM layer. If they often disagree and one is wrong, the LLM earns its place.

## Bằng tiếng Việt — giải thích đơn giản
Có hai cách đơn giản để chọn món hàng tốt nhất. Kiểm tra số 4 hỏi: hai cách này có thường chọn **món khác nhau** không, và khi khác nhau thì có một cách chọn **sai** không?

- Nếu hai cách gần như lúc nào cũng chọn giống nhau → không cần thêm LLM.
- Nếu hai cách thường chọn khác nhau, và một cách hay chọn sai → LLM mới thật sự có việc để làm.

## The concrete example — milk

You search: **"best milk for my family"** / *"sữa tốt nhất cho gia đình"*.

**Way 1 — by words (the LLM / Zhu way).** It reads the words "best" and "value" and picks the big bulk pack, because a big pack *sounds* like the best deal.

**Way 2 — by numbers (the household-features way).** It looks at the numbers: price per ounce *actually finished*, pack size, and how fast your household drinks milk. It picks the smaller pack, because your family won't finish the big one before it goes bad — so the big pack is really more expensive per ounce you drink.

- If Way 1 and Way 2 pick the **same** milk most of the time → the check says the LLM adds little.
- If they pick **different** milk often, and a human judge says one of them is wrong → the LLM layer is doing real work, and we only call it in on those disagreements. That is the "gate": the LLM is used only where the two disagree.

## Ví dụ cụ thể — sữa

Bạn tìm: **"sữa tốt nhất cho gia đình"**.

**Cách 1 — chọn theo chữ (LLM).** Nó đọc chữ "tốt nhất" và chọn hộp sữa lớn, vì hộp lớn *nghe* như rẻ nhất.

**Cách 2 — chọn theo số (đặc điểm gia đình).** Nó tính: giá mỗi ounce *thật sự uống hết*, cỡ hộp, và nhà bạn uống sữa nhanh hay chậm. Nó chọn hộp nhỏ hơn, vì nhà bạn uống không hết hộp lớn trước khi sữa hỏng — nên hộp lớn thật ra đắt hơn tính theo lượng uống được.

- Nếu hai cách chọn **giống nhau** hầu hết thời gian → LLM không giúp thêm bao nhiêu.
- Nếu hai cách chọn **khác nhau** thường xuyên, và người chấm nói một cách chọn sai → LLM mới thật sự có ích, và ta chỉ dùng LLM ở những chỗ hai cách không đồng ý. Đó là "cửa" (gate).

## What the check measures (the numbers, in plain words)
- **Gate rate:** out of 100 searches, on how many do the two ways disagree? That is the share where the LLM would be called in.
  - **Below 10 in 100** → too rare, a niche optimisation.
  - **Above 60 in 100** → the gate isn't saving anything; the design needs rethinking.
- **Discordant-and-wrong pairs:** the cases where they disagree *and* a human label says one of them is wrong. Only those cases can prove the LLM helps.

## What Mark needs to run it (when he's ready)
A sample of real grocery queries, both rankers built on the same sample, and human labels on a small labelled sample so we can tell which ranker was wrong. No result yet — this check is still waiting on his internal data.

*Source: audit-checkpoints/check-4-disagreement-audit.md in github.com/quocnh/basket-super-hints. Written 2026-12-07, after Mark asked for a simpler explanation and an example, in Vietnamese.*
