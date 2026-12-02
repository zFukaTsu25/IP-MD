
วิธีเรียก
API: GET /api/v1/catalog/products; ส่วน available ส่งหรือไม่ก็ได้ แต่ถ้าส่งต้องเป็น true หรือ false เท่านั้น


Request Flow
 ผุ้ใช้ส่ง Request -> TypeBox ตรวจ Type query  -> handler ตรวจค่า -> ดึงข้อมูล/กรองสินค้า -> ส่ง Response กลับ
 

รูปแบบ Response
กรณีสำเร็จ
{
  "data": [
    {
      "id": "notebook",
      "name": "สมุดบันทึก",
      "price": 12900,
      "available": true
    }
  ]
}


กรณีส่งค่า Query ไม่ถูกต้อง
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Query parameter 'available' must be 'true' or 'false'"
  }
}


ตารางผลที่คาด
| ค่าที่ส่งใน query | HTTP status ที่คาด | ผลตอบกลับที่คาด | เหตุผล |
| available=yes | 422 | error code VALIDATION_ERROR | yes ไม่ใช่ค่าที่ API อนุญาต |
| ไม่ส่ง available | 200 | สินค้าทั้งหมด | available เป็น optional ดังนั้นไม่ส่งจะได้ข้อมูลทั้งหมด |
| available=true | 200 | สินค้าที่ว่าง | true เป็นค่าที่ API อนุญาต |
| available=false | 200 | สินค้าที่ไม่ว่าง | false เป็นค่าที่ API อนุญาต |
| available= | 422 | error code VALIDATION_ERROR | ค่าว่าง ไม่ใช่ค่าที่ API อนุญาต |