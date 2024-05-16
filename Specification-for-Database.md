- [1. Users](#1-users)
- [2. Books](#2-books)
- [3. Authors](#3-authors)
- [4. Categories](#4-categories)
- [5. Feedbacks](#5-feedbacks)
- [6. Shippers](#6-shippers)
- [7. Publishers](#7-publishers)
- [8. Orders](#8-orders)
- [9. OrderDetails](#9-order-details)
- [10. Promotions](#9-promotions)
- [11. Books\_Categories](#9-books_categories)
- [12. References between tables](#10-references-between-tables)

## 1. Database Specification <!-- omit in toc -->
We choose MySQL as our database management system. The database is hosted on AWS RDS. The database is designed with 9 tables: `users`, `questions`, `categories`, `rooms`, `participants`, `quizzes`, `user_questions`, `quiz_questions`, `room_participants`. The database diagram is shown below:

![ER diagram](https://lh3.googleusercontent.com/fife/AKsag4NqdK6R3YZhQQ4WTYR84Kq-SO5Y7ohIKZXKDzTkbp6M-lDj6nLUxeHxz3HLCC8dSNSMUuvCRsPpW17IgEynUZ9gB8Gc61THxefhMHwy2LjZn1Af1NZVqKDhj-EhHeD7xFCfER5uSLDGiQ4XVyRfaZi4aLfb1uGPtkU9FbCQkQ1RI8Hcdb8vWVnXXtuGjEuvq25h6yyJX40UZvfJX5bTScWQhqvhbb5tcFNbDWsTeceoSE4GdaHE_mQRUX3HDRZirV6CKr-d2g9w-hLArbC5lq5bgxemGgAOBx_B2U_biovT8cdk02vMA1AzkXPJlXuTsti7-uA1PprBvC7-uTZ-YvRAXpLGAsN0__fyXbe3roeGGII81ZlUP6R8aSRYROgJyd57hTmJ8C1NXwvfmy9g_m1h8y6i_CzaEXkB4JVLarlZFgHC1xF6hrsEi1M5agQQcT-wQgndGBC_8HJl9bdxzxN7_Nqc82x41SH4aGeDieEXCAIhil4HmUFfOa2xPen8d6pFVgV3yw04o0pyJaQb95zxsMwurhFzqUWEzoAjgfCwzEUKuLtjPZbdWVU3CFLrh9P1wq-N6EtyaEWy3zE9TP3BhwbA2l-Wdo_hLQJG0FI9e52zsU-6VtGRjsk5uy0GmaoWPKh-DNmo8ZOrMro3n8VgMIhK_01cU3cAUVmqVGEMjLolTw6vR-SVzAi2TYVB7BrB061lluOmL4VDgbv6t_lzwNFqQ1EoV47oStbXkfsjRHKdD4QGUmITGO38XtZ8j44adj54QlLn0A_PVxR6L3x8JV4Sck5r1v8ixz79BifvOo7cB5KXNpLBePDpjSZt0rwtWpwVNuInmYDoFAg9Q-FTUyl7kCFkV27vO-0aCgloLeLLd9ohb3QMu2zEgy3YbwUYNMBlJoK-bIesnz-W-ahGsKWCM2Q4R-9tPtqspbSv8Rf6THdtB2nqn2ZyVCnyxYD3dk3E7INrm-Ja6GyhyITIxtP9MkZhI3Ot9GY43kHW_PoULkSETZwT0ikeXKV8o7OBAqpu9Axr7vNn4ex28Fk530bz53tApDZh1ePo2HzaPXt5gth6RrfMfS6IOEpv_S83bQCaXoZFTbEV_jprWZaJH77BTTB-K57fvBpZevqH9EBqdKLsZEIFZRgydfZNMBFw8V76nmoOgyyHB3OVtKN1OwnBvZfOloOmQvUZvWrP8FAu76tORdWYxaFS85ocJwUvmulSa9jrdgkUgWSzmHrH4gzh7I_w_QGtw4kzkqLlVybTCC4nABajlEekkLlRO1lhj5a2OhI561tYnP1DJIOcC03ta3VWFTD1Jb7isuHesqmwW29BJ9piYVhArvAKyiwZFATBm2fxBfdbRDbxhFBJhrjeK5q1wg3VT8YfpnNh-2d1Kjn8-GF6E0ROiPIQsFDWg3HxtmC0nUL5tmAvfEJG_f4TstPbz0nU5JFtiJn6W48pQ9RjJI0eBumRy0H_tTc4udZR4-Rv3X2vU6KR78OGmuFLgVctdVBwOfr2bPulpoaQR1MTTrit8xlb0YkXJtmCI-Y4jHyECKVndQVbPXa_6Edu9l7o0dcr_VtyYo4GJ_wL8JK8CRAx3o3OrLF46xXVjVrGMC-cWw=w1920-h944)

### 1. Users

DDL command for creating `users` table:

```
CREATE TABLE "users" (
    "id" TEXT NOT NULL,
    "authId" TEXT,
    "email" TEXT NOT NULL,
    "address" TEXT,
    "password" TEXT,
    "avatar" TEXT,
    "displayName" TEXT NOT NULL,
    "gender" "Gender",
    "phone" TEXT,
    "isLogin" BOOLEAN NOT NULL,
    "loginFrom" TEXT,
    "status" INTEGER NOT NULL,
    "attempts" INTEGER NOT NULL DEFAULT 0,
    "role" "Role" NOT NULL DEFAULT 'CUSTOMER',
    "accessToken" TEXT,
    "confirmToken" TEXT,
    "refreshToken" TEXT,
    "resetToken" TEXT,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "users_pkey" PRIMARY KEY ("id")
);

```
Columns description:

| Column        | Type         | Key         | Description                                    |
| ------------- | ------------ | ----------- | ---------------------------------------------- |
| `id`          | VARCHAR(191) | Primary key | Unique identifier for each user.               |
| `displayName` | VARCHAR(191) |             | Display name of the user.                      |
| `password`    | VARCHAR(191) |             | Password of the user.                          |
| `email`       | VARCHAR(191) |             | Email of the user.                             |
| `address`     | VARCHAR(191) |             | Address of the user.                           |
| `gender`      | TEXT         |             | Gender of the user.                            |
| `phone`       | TEXT         |             | Phone number of the user.                      |
| `attempts`    | INTEGER      |             | Numbers user attempts login failed.            |
| `avatar`      | TEXT         |             | Avatar of the user.                            |
| `isLogin`     | BOOLEAN      |             | Indicates whether the user is logged in.       |
| `role`        | VARCHAR(191) |             | Role of the user (admin, user).                |
| `status`      | INTEGER      |             | User status (0: Inactive, 1: Active).          |
| `authId`      | VARCHAR(191) |             | Authentication ID of the user (if applicable). |
| `loginFrom`   | VARCHAR(191) |             | Login from (if applicable).                    |
| `accessToken` | TEXT         |             | Access token of the user (if applicable).      |
| `refreshToken`| TEXT         |             | Refresh token of the user (if applicable).     |
| `confirmToken`| TEXT         |             | Confirm token of the user (if applicable).     |
| `resetToken`  | TEXT         |             |  Reset token of the user (if applicable).      |
| `createdAt`   | DATETIME(3)  |             | Date and time of user creation.                |
| `updatedAt`   | DATETIME(3)  |             | Date and time of last user update.             |

### 2. Books

DDL command for creating `books` table:

```
CREATE TABLE "books" (
    "id" TEXT NOT NULL,
    "authorId" TEXT NOT NULL,
    "publisherId" TEXT NOT NULL,
    "thumbnail" TEXT NOT NULL,
    "title" TEXT NOT NULL,
    "slug" TEXT NOT NULL,
    "description" TEXT NOT NULL,
    "price" DOUBLE PRECISION NOT NULL,
    "discount" INTEGER NOT NULL DEFAULT 0,
    "amount" INTEGER NOT NULL DEFAULT 0,
    "soldNumber" INTEGER NOT NULL DEFAULT 0,
    "isDeleted" BOOLEAN NOT NULL DEFAULT false,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "books_pkey" PRIMARY KEY ("id")
);
```
Columns description:
| Column       | Type         | Key         | Description                                               |
| ------------ | ------------ | ----------- | --------------------------------------------------------- |
| `id`         | VARCHAR(191) | Primary key | Unique identifier for each book.                          |
| `authorId`   | VARCHAR(191) | Foreign key | Identifier of the user who books's author .               |
| `publisherId`| VARCHAR(191) | Foreign key | Identifier of the user who books's publisher.             |
| `title`      | TEXT         |             | Book's title.                                             |
| `thumbnail`  | TEXT         |             | URL image of the book.                                    |
| `slug`       | TEXT         |             | Slug of the book.                                         |
| `description`| TEXT         |             | Description about the book.                               |
| `price`      | INTEGER      |             | Book's price.                                             | 
| `discount`   | INTEGER      |             | Book's discount.                                          |
| `amount`     | INTEGER      |             | Number of books in stock.                                 |
| `soldNumber` | INTEGER      |             | Number of books are sold out.                             |
| `isDeleted`  | BOOLEAN|     |             | Check contrain book is deleted or not before buying       |
| `createdAt`  | DATETIME(3)  |             | Date and time of question creation.                       |
| `updatedAt`  | DATETIME(3)  |             | Date and time of last question update.                    |

### 3. Authors

DDL command for creating `authors` table:
```
CREATE TABLE "authors" (
    "id" TEXT NOT NULL,
    "name" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "authors_pkey" PRIMARY KEY ("id")
);
```
Columns description:

| Column            | Type         | Key         | Description                                                    |
| ----------------- | ------------ | ----------- | -------------------------------------------------------------- |
| `id`              | VARCHAR(191) | Primary key | Unique identifier for each author.                             |
| `name`            | TEXT         |             | Author's name.                                                 |
| `createdAt`       | DATETIME(3)  |             | Date and time of quiz creation.                                |
| `updatedAt`       | DATETIME(3)  |             | Date and time of last quiz update.                             |

### 4. Categories

DDL command for creating `categories` table:
```
CREATE TABLE "categories" (
    "id" TEXT NOT NULL,
    "title" TEXT NOT NULL,
    "thumbnail" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "categories_pkey" PRIMARY KEY ("id")
);
```
Columns description:
| Column      | Type         | Key         | Description                                        |
| ----------- | ------------ | ----------- | -------------------------------------------------- |
| `id`        | VARCHAR(191) | Primary key | Unique identifier for each category.               |
| `title`     | VARCHAR(191) |             | Category's title.                                  |
| `thumbnail` | TEXT         |             | URL image of category.                             |
| `createdAt` | DATETIME(3)  |             | Date and time of category creation.                |
| `updatedAt` | DATETIME(3)  |             | Date and time of last category update.             |

### 5. Feedbacks

DDL command for creating `feedbacks` table:
```
CREATE TABLE "feedbacks" (
    "id" TEXT NOT NULL,
    "bookId" TEXT NOT NULL,
    "userId" TEXT NOT NULL,
    "content" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "feedbacks_pkey" PRIMARY KEY ("id")
);
```
Columns description:
| Column       | Type         | Key         | Description                                               |
| ------------ | ------------ | ----------- | --------------------------------------------------------- |
| `id`         | VARCHAR(191) | Primary key | Unique identifier for each feedback                       |
| `bookId`     | VARCHAR(191) | Foreign key | Identifier of the book.                                   |
| `userId`     | VARCHAR(191) | Foreign key | Identifier of the user.                                   |
| `content`    | VARCHAR(191) |             | Feedback content.                                         |
| `rating`     | INTEGER      |             | Rating of the user about the book.                        |
| `createdAt`  | DATETIME(3)  |             | Date and time of feedback creation.                       |
| `updatedAt`  | DATETIME(3)  |             | Date and time of last feedback update.                    |


### 6. Shippers

DDL command for creating `shippers` table:
```
CREATE TABLE "shippers" (
    "id" TEXT NOT NULL,
    "companyName" TEXT NOT NULL,
    "phone" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "shippers_pkey" PRIMARY KEY ("id")
);
```

Columns description:
| Column        | Type         | Key          | Description                                                        |
| ------------- | ------------ | --- | --------------------------------------------------------------------------- |
| `id`          | VARCHAR(191) | Primary key  | Unique identifier for each shipper.                                |
| `companyName` | TEXT         |              | Company name of the shipper.                                       |
| `phone`       | TEXT         |              | Phone number of the shipper.                                       |
| `createdAt`   | DATETIME(3)  |              | Date and time of shipper creation.                                 |
| `updatedAt`   | DATETIME(3)  |              | Date and time of last shipper update.                              |

### 7. publishers

DDL command for creating `publishers` table:
```
CREATE TABLE "publishers" (
    "id" TEXT NOT NULL,
    "name" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "publishers_pkey" PRIMARY KEY ("id")
);

```

Columns description:
| Column        | Type         | Key          | Description                                                        |
| ------------- | ------------ | --- | --------------------------------------------------------------------------- |
| `id`          | VARCHAR(191) | Primary key  | Unique identifier for each shipper.                                |
| `name`        | TEXT         |              | Name of the publisher.                                             |
| `createdAt`   | DATETIME(3)  |              | Date and time of publisher creation.                               |
| `updatedAt`   | DATETIME(3)  |              | Date and time of last publisher update.                            |


### 8. Orders

DDL command for creating `orders` table:

```
CREATE TABLE "orders" (
    "id" TEXT NOT NULL,
    "userId" TEXT NOT NULL,
    "shipperId" TEXT NOT NULL,
    "recieverName" TEXT NOT NULL,
    "address" TEXT NOT NULL,
    "recieverPhone" TEXT NOT NULL,
    "note" TEXT NOT NULL,
    "status" TEXT NOT NULL,
    "amount" DOUBLE PRECISION NOT NULL,
    "totalPrice" DOUBLE PRECISION NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "orders_pkey" PRIMARY KEY ("id")
);
```

Columns description:
| Column          | Type         | Key | Description                                                                 |
| -----------     | ------------ | --- | --------------------------------------------------------------------------- |
| `id`            | VARCHAR(191) | Primary key | Unique identifier for each order.                                   |
| `userId`        | VARCHAR(191) | Foreign key | Identifier of the user who created the order.                       |
| `shipperId`     | VARCHAR(191) | Foreign key | Identifier of the shipper.                                          |
| `recieverName`  | VARCHAR(191) |             | The name of the person who recieve the order.                       |
| `recieverPhone` | VARCHAR(191) |             | The name of the person who recieve the order.                       |
| `address`       | VARCHAR(191) |             | The address of the reciever.                                        |
| `note`          | VARCHAR(191) |             | Note of the order.                                                  |
| `status`        | INTEGER      |             | Status of order (0: Pending, 1: Completed, 2: Shipped, 3: Cancel    |
| `amount`        | INTEGER      |             | Total books in order.                                               |
| `totalPrice`    | INTEGER      |             | Total prices of the order.                                          |
| `createdAt`     | DATETIME(3)  |             | Date and time of order creation.                                    |
| `updatedAt`     | DATETIME(3)  |             | Date and time of last order update.                                 |

### 9. Order_details

DDL command for creating `order_details` table:

```
CREATE TABLE "order_details" (
    "id" TEXT NOT NULL,
    "orderId" TEXT NOT NULL,
    "bookId" TEXT NOT NULL,
    "amount" INTEGER NOT NULL,
    "price" INTEGER NOT NULL,
    "totalPrice" INTEGER NOT NULL,
    "discount" INTEGER NOT NULL,
    "orderDate" TIMESTAMP(3) NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "order_details_pkey" PRIMARY KEY ("id")
);
```
Columns description:
| Column          | Type         | Key | Description                                                                 |
| --------------- | ------------ | --- | --------------------------------------------------------------------------- |
| `id`            | VARCHAR(191) | Primary key | Unique identifier for each order item.                              |
| `orderId`       | VARCHAR(191) | Foreign key | Identifier of the order which the order item in.                    |
| `bookId`        | VARCHAR(191) | Foreign key | Identifier of the book.                                             |
| `discount`      | INTEGER      |             | Discount of the order item.                                         |
| `price`         | INTEGER      |             | Price of the order item.                                            |
| `amount`        | INTEGER      |             | Total order items.                                                  |
| `totalPrice`    | INTEGER      |             | Total prices of the order item.                                     |
| `orderDate`     | DATETIME(3)  |             | Date buying the order.                                              |
| `createdAt`     | DATETIME(3)  |             | Date and time of order creation.                                    |
| `updatedAt`     | DATETIME(3)  |             | Date and time of last order update.                                 |



### 10. References between tables

DDL command for adding foreign key constraints between tables:
```
ALTER TABLE `questions` ADD CONSTRAINT `questions_userId_fkey` FOREIGN KEY (`userId`) REFERENCES `users`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `questions` ADD CONSTRAINT `questions_categoryId_fkey` FOREIGN KEY (`categoryId`) REFERENCES `categories`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `quizzes` ADD CONSTRAINT `quizzes_userId_fkey` FOREIGN KEY (`userId`) REFERENCES `users`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `quiz_questions` ADD CONSTRAINT `quiz_questions_quizId_fkey` FOREIGN KEY (`quizId`) REFERENCES `quizzes`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `quiz_questions` ADD CONSTRAINT `quiz_questions_questionId_fkey` FOREIGN KEY (`questionId`) REFERENCES `questions`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `participants` ADD CONSTRAINT `participants_userId_fkey` FOREIGN KEY (`userId`) REFERENCES `users`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `participants` ADD CONSTRAINT `participants_quizId_fkey` FOREIGN KEY (`quizId`) REFERENCES `quizzes`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `user_questions` ADD CONSTRAINT `user_questions_participantId_fkey` FOREIGN KEY (`participantId`) REFERENCES `participants`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `user_questions` ADD CONSTRAINT `user_questions_userId_fkey` FOREIGN KEY (`userId`) REFERENCES `users`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `user_questions` ADD CONSTRAINT `user_questions_questionId_fkey` FOREIGN KEY (`questionId`) REFERENCES `questions`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `rooms` ADD CONSTRAINT `rooms_userId_fkey` FOREIGN KEY (`userId`) REFERENCES `users`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `rooms` ADD CONSTRAINT `rooms_quizId_fkey` FOREIGN KEY (`quizId`) REFERENCES `quizzes`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `room_participants` ADD CONSTRAINT `room_participants_participantId_fkey` FOREIGN KEY (`participantId`) REFERENCES `participants`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE `room_participants` ADD CONSTRAINT `room_participants_roomId_fkey` FOREIGN KEY (`roomId`) REFERENCES `rooms`(`id`) ON DELETE RESTRICT ON UPDATE CASCADE;
```
Foreign key constraints description:

| Table name          | Column name     | Referenced table | Referenced column |
| ------------------- | --------------- | ---------------- | ----------------- |
| `questions`         | `userId`        | `users`          | `id`              |
| `questions`         | `categoryId`    | `categories`     | `id`              |
| `quizzes`           | `userId`        | `users`          | `id`              |
| `quiz_questions`    | `quizId`        | `quizzes`        | `id`              |
| `quiz_questions`    | `questionId`    | `questions`      | `id`              |
| `participants`      | `userId`        | `users`          | `id`              |
| `participants`      | `quizId`        | `quizzes`        | `id`              |
| `user_questions`    | `participantId` | `participants`   | `id`              |
| `user_questions`    | `userId`        | `users`          | `id`              |
| `user_questions`    | `questionId`    | `questions`      | `id`              |
| `rooms`             | `userId`        | `users`          | `id`              |
| `rooms`             | `quizId`        | `quizzes`        | `id`              |
| `room_participants` | `participantId` | `participants`   | `id`              |
| `room_participants` | `roomId`        | `rooms`          | `id`              |