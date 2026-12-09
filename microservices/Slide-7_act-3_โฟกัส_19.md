# Act 3 — บันทึกผลทดสอบ authentication และ authorization

ชื่อเล่น: โฟกัส  เลขที่: 19

| กรณีตรวจ | ผลที่คาด | ผลที่ตรวจจริง | สถานะ |
| --- | --- | --- | --- |
| ไม่มี cookie: resources | 401 และ UNAUTHENTICATED | 401 {"error":{"code":"UNAUTHENTICATED"}} | ผ่าน |
| unknown session: resources | 401 และ UNAUTHENTICATED | 401 {"error":{"code":"UNAUTHENTICATED"}} | ผ่าน |
| buyer: resources | 200 และรายการสินค้าตาม contract | 200 พร้อมรายการ res-201, res-202 | ผ่าน |
| buyer: admin audit | 403 และ FORBIDDEN; ไม่มีข้อมูล audit | 403 {"error":{"code":"FORBIDDEN"}} | ผ่าน |
| admin: admin audit | 200 และ data.allowed เป็น true | 200 {"data":{"allowed":true}} | ผ่าน |
| bun test | 4 tests ผ่าน | 4 pass, 0 fail | ผ่าน |
| bun run check | คำสั่งสำเร็จ |  30 pass 0 fail | ผ่าน |
| curl ไม่มี cookie: resources | 401 และ UNAUTHENTICATED | 401 Unauthorized, {"error":{"code":"UNAUTHENTICATED"}} | ผ่าน |
| curl buyer: resources | 200 และรายการสินค้าตาม contract | 200 OK, รายการ res-201, res-202 | ผ่าน |
| curl buyer: admin audit | 403 และ FORBIDDEN; ไม่มีข้อมูล audit | 403 Forbidden, {"error":{"code":"FORBIDDEN"}} | ผ่าน |
| curl admin: admin audit | 200 และ data.allowed เป็น true | 200 OK, {"data":{"allowed":true}} | ผ่าน |

## บันทึก output จริงของ test/check และ status/body จาก curl:

### bun test
```
PS C:\work\code\IP\microservices> bun test test/auth.test.ts                          
bun test v1.4.5 (a7733435c)                             
   
test\auth.test.ts:
✓ rejects a request without a session [6.14ms]
✓ rejects an unknown session [0.30ms]
✓ allows buyer resources but denies admin audit [0.57ms]
✓ allows the seeded admin session to access admin audit [0.10ms]

 4 pass
 0 fail
 10 expect() calls
Ran 4 tests across 1 file. [58.00ms]
```
### bun run check
```
PS C:\work\code\IP\microservices> bun run check
$ bun run lint && bun run typecheck && bun run test
$ eslint .
$ tsc --noEmit
$ bun test
bun test v1.4.5 (a7733435c)

test\auth.test.ts:
✓ rejects a request without a session [6.06ms]
✓ rejects an unknown session [0.30ms]
✓ allows buyer resources but denies admin audit [0.37ms]
✓ allows the seeded admin session to access admin audit [0.09ms]

test\catalog.test.ts:
✓ คืน fixture ทั้งหมดเมื่อไม่ส่ง available [5.69ms]
✓ กรอง available=true [0.30ms]
✓ กรอง available=false [0.12ms]
✓ ปฏิเสธ available=yes ด้วย error body ตามข้อเสนอ [0.26ms]
✓ ปฏิเสธ available= ด้วย status และ body เดียวกัน [0.12ms]

test\health.test.ts:
✓ health route > returns the validated health response [0.57ms]

test\products.test.ts:
✓ Products CRUD API > ไม่มีข้อมูล → ได้ array ว่าง และอ่าน B02, A01 → ได้เรียง A01, B02 [40.23ms]
✓ Products CRUD API > เพิ่มข้อมูลถูกต้อง → ได้ 201 และอ่านข้อมูลที่เพิ่มกลับได้ [17.83ms]
✓ Products CRUD API > อ่าน id ที่ไม่มี → ได้ 404 [11.62ms]
✓ Products CRUD API > เพิ่ม code (sku) ซ้ำ → ได้ 409 และไม่เพิ่มแถวใหม่ [19.10ms]
✓ Products CRUD API > เพิ่ม code (sku) ว่างหรือมีแต่ช่องว่าง → ได้ 422 และไม่เพิ่มแถว [12.10ms]
✓ Products CRUD API > แก้ไขข้อมูลและลบข้อมูลที่มีอยู่ → ผลและข้อมูลตรง contract [34.14ms]
✓ rollback เมื่อเพิ่ม code ซ้ำ [2.62ms]

test\week2-product.test.ts:
✓ quantity 1 [0.03ms]
✓ quantity 2 [0.03ms]
✓ quantity 5 [0.02ms]
✓ zero quantity [0.02ms]
✓ quantity above five [0.03ms]
✓ fractional quantity [0.03ms]
✓ unavailable product [0.02ms]
✓ product remains unchanged [0.02ms]
✓ unavailable pen product [0.02ms]

src\db\schema.test.ts:
✓ ข้อมูลถูกต้องบันทึกสำเร็จและ isActive เริ่มต้นเป็น true [2.44ms]
✓ code ซ้ำถูกปฏิเสธด้วย UNIQUE [1.85ms]
✓ name เป็น NULL ถูกปฏิเสธด้วย NOT NULL [2.63ms]
✓ id เป็น NULL ถูกปฏิเสธด้วย NOT NULL [1.72ms]

 30 pass
 0 fail
 70 expect() calls
Ran 30 tests across 6 files. [241.00ms]
```
### Curl
```
1.ไม่มี cookie
HTTP/1.1 401 Unauthorized
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 17:58:26 GMT
Content-Length: 36

{"error":{"code":"UNAUTHENTICATED"}}
```

```
2. ส่ง cookie ของ buyer ไปยัง resources
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 18:05:28 GMT
Content-Length: 73

{"data":[{"id":"prod-1","name":"notebook"},{"id":"prod-2","name":"pen"}]}
```

```
3. ส่ง cookie ของ buyer ไปยัง admin audit
HTTP/1.1 403 Forbidden
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 18:06:26 GMT
Content-Length: 30

{"error":{"code":"FORBIDDEN"}}
```

```
4. ส่ง cookie ของ admin ไปยัง admin audit
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 18:07:08 GMT
Content-Length: 25

{"data":{"allowed":true}}
```
## คำอธิบายรายบุคคล
ตอนแรกที่ส่งคำขอแบบไม่มีcookieไป ตัวเว็บยังไม่รู้จักว่าใครเป็นคนส่งมาเลยส่ง 401 ไปเพื่อบอกว่าไม่รู้จักเลยไม่ให้เข้า แต่พอส่งแบบ cookie ของ buyer ไปจะดู product ตัวเว็บก็อ่อรู้จักให้เข้าไป แต่พอจะส่ง cookie ของ buyer ไปยัง admin audit เว็บก็เห็น cookie ไม่ตรงกับที่กำหนดไว้ก็ไม่ให้เข้าพร้อมส่ง 403 ไปเพื่อบอกว่าไม่อนุญาติให้เข้า พอส่ง cookie ของ admin ไปยัง admin audit เว็บก็เห็นว่า cookie ถูกก็ให้เข้าไป