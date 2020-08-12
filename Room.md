<table border="1">
  <tr>
    <th>메소드</th>
    <th>경로</th>
    <th>설명</th>
  </tr>
   <tr>
      <td>POST</td>
      <td>/room/checkroomid</td>
      <td>입장코드 생성</td>
  </tr>
</table>

## Request Header


    {
        "Content-Type" : "application/json"> 
    }

## Request body

    {
        "count" : 8
    }

* count : 참여 인원 수

## Response Body
**success**

    {
        "status" : 200,
        "success" : true,
        "message": "입장코드 생성 success",
        "data" : {"roomID" : "123456"}
    }

**fail**

    {
        "status" : 400,
        "success" : false,
        "message": "입장코드 생성 fail"
    }
    