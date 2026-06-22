# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

---

# Đáp án lựa chọn: Phương án B

---

# 1. Phân tích lý do lựa chọn

Phương án B là prompt tối ưu nhất vì không chỉ yêu cầu AI trả lời nhanh mà còn xây dựng một quy trình học kiến thức kỹ thuật nâng cao.

Spring AOP là một chủ đề có tính trừu tượng cao với nhiều khái niệm:

- Aspect
- JoinPoint
- Pointcut
- Advice
- Cross-cutting Concern

Nếu chỉ yêu cầu AI viết code ngay, người học có thể sử dụng được nhưng không hiểu bản chất.

Phương án B áp dụng đúng 3 nguyên tắc học kỹ thuật nâng cao:

- Level-based Explanation.
- Comparative Analysis.
- Practical Examples.

---

# 2. Phân tích theo nguyên tắc học kỹ thuật nâng cao

## 1. Level-based Explanation (Giải thích theo nhiều cấp độ)

Prompt yêu cầu AI giải thích AOP theo 2 mức:

---

## Cấp độ người mới

AI sử dụng ví dụ đời sống:

Ví dụ:

Camera giao thông có một lớp kiểm tra bên ngoài.

Xe đi qua:

```
Xe -> Trạm kiểm tra -> Tiếp tục đi
```

Trạm kiểm tra không thay đổi xe,
nhưng thêm chức năng:

- Ghi nhận.
- Kiểm tra.
- Phát hiện lỗi.

Tương tự AOP thêm logic phụ vào chương trình.

---

## Cấp độ Senior Developer

AI giải thích:

### Aspect

Là module chứa logic dùng chung.

Ví dụ:

```text
Logging Aspect
```

chứa chức năng ghi log.

---

### JoinPoint

Là điểm chương trình có thể can thiệp.

Ví dụ:

Một method trong Service.

---

### Pointcut

Là biểu thức xác định nơi áp dụng Aspect.

Ví dụ:

```java
execution(* com.demo.service.*.*(..))
```

---

### Advice

Là hành động được thực hiện.

Ví dụ:

```java
@Before
@After
@Around
```

---

# 2. Comparative Analysis

Prompt yêu cầu so sánh AOP và OOP.

Điều này giúp người học hiểu:

OOP xử lý:

```
Đối tượng và hành vi
```

AOP xử lý:

```
Logic cắt ngang nhiều nơi
```

Ví dụ:

Logging:

Nếu dùng OOP:

```java
service.method(){

 log.info();

}
```

Phải viết nhiều lần.

Dùng AOP:

Một Aspect áp dụng toàn bộ Service.

---

# 3. Practical Examples

Prompt yêu cầu:

- Có code Spring Boot.
- Có @Aspect.
- Có @Before / @After.
- Có chú thích.

Giúp chuyển từ:

```
Lý thuyết
```

sang:

```
Ứng dụng thực tế
```

---

# 3. Phân tích 5 thành phần Prompt

## Role (Vai trò)

Nội dung:

```text
Đóng vai System Architect giàu kinh nghiệm sư phạm
```

Giúp AI vừa có kiến thức hệ thống,
vừa có cách giảng dễ hiểu.

---

## Goal (Mục tiêu)

Nội dung:

```text
Giúp tôi học hiểu Spring AOP
```

AI tập trung vào học tập,
không chỉ sinh code.

---

## Context (Ngữ cảnh)

Bao gồm:

- Ghi log Service.
- Cross-cutting Concern.
- Spring Boot.

Giúp AI biết mục đích sử dụng AOP.

---

## Constraint (Ràng buộc)

Yêu cầu:

- Hai cấp độ giải thích.
- Bảng so sánh.
- Ví dụ code.

Giúp đầu ra có cấu trúc.

---

## Format (Định dạng)

Yêu cầu:

- Phần giải thích.
- Bảng.
- Code.

Giúp người học dễ tiếp thu.

---

# 4. Phân tích phương án A

Nội dung:

```text
Giải thích Spring AOP và viết ví dụ.
```

Phương án A chưa tốt.

---

## Thiếu Level-based Explanation

AI chỉ giải thích chung.

Người mới có thể không hiểu:

- Aspect.
- Pointcut.
- Advice.

---

## Thiếu Comparative Analysis

Không so sánh:

AOP vs OOP.

Do đó khó hiểu tại sao cần dùng AOP.

---

## Thiếu Context

Không nói rõ:

- Dự án Spring Boot.
- Logging Service.

AI có thể sinh ví dụ không phù hợp.

---

# 5. Phân tích phương án C

Nội dung:

```text
Viết class Aspect và giải thích pom.xml
```

Phương án C tập trung vào code.

---

## Vấn đề 1: Thiếu giải thích bản chất

Không yêu cầu:

- Khái niệm Aspect.
- Pointcut.
- Advice.

Người học chỉ copy code.

---

## Vấn đề 2: Không có so sánh

Không biết:

Khi nào dùng AOP thay vì OOP.

---

## Vấn đề 3: Sai trọng tâm

Bài toán yêu cầu học kiến thức.

Không phải chỉ cấu hình thư viện.

---

# 6. Code Java Aspect ghi log do AI sinh ra

```java
package com.example.demo.aspect;


import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;



@Aspect
@Component
public class LoggingAspect {


    private final Logger logger =
            LoggerFactory.getLogger(
                    LoggingAspect.class
            );



    /*
       Pointcut:

       Áp dụng cho toàn bộ method
       trong package service
    */


    @Before(
        "execution(* com.example.demo.service.*.*(..))"
    )
    public void beforeMethod(
            JoinPoint joinPoint
    ){


        logger.info(
            "Bắt đầu chạy method: {}",
            joinPoint.getSignature()
                     .getName()
        );


    }




    @After(
        "execution(* com.example.demo.service.*.*(..))"
    )
    public void afterMethod(
            JoinPoint joinPoint
    ){


        logger.info(
            "Kết thúc method: {}",
            joinPoint.getSignature()
                     .getName()
        );


    }


}
```

---

# 7. Service sử dụng Aspect

```java
package com.example.demo.service;


import org.springframework.stereotype.Service;



@Service
public class UserService {



    public void createUser(){


        System.out.println(
            "Create new user"
        );


    }


}
```

---

# 8. Kết quả hoạt động

Khi gọi:

```java
userService.createUser();
```

Console:

```
Bắt đầu chạy method: createUser

Create new user

Kết thúc method: createUser
```

Không cần viết:

```java
logger.info()
```

trong từng Service.

---

# Kết luận

Phương án B tối ưu nhất vì:

- Giải thích theo nhiều cấp độ.
- Có so sánh kiến thức.
- Có ví dụ thực tế.
- Giúp người học hiểu bản chất trước khi code.

Phương án A và C chỉ tập trung vào câu trả lời ngắn,
không phù hợp để học kiến thức kỹ thuật nâng cao.