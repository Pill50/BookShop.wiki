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
We choose PostgreSQL as our database management system. The database is hosted on AWS RDS. The database is designed with 9 tables: `users`, `questions`, `categories`, `rooms`, `participants`, `quizzes`, `user_questions`, `quiz_questions`, `room_participants`. The database diagram is shown below:

![ER diagram](https://github.com/Pill50/BookShop/assets/70811800/cf19bccd-5d49-4800-ad1e-90dfca82157d)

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

ALTER TABLE "feedbacks" ADD COLUMN     "rating" INTEGER NOT NULL DEFAULT 1;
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

CREATE TYPE "OrderStatus" AS ENUM ('PENDING', 'COMPLETED', 'SHIPPED', 'CANCELED');
ALTER TABLE "orders" ALTER COLUMN "note" DROP NOT NULL;
ALTER TABLE "orders" DROP COLUMN "status",
ADD COLUMN     "status" "OrderStatus" NOT NULL;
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

### 10. Promotions

DDL command for creating `promotions` table:

```
CREATE TABLE "Promotion" (
    "id" SERIAL NOT NULL,
    "type" "PromotionType" NOT NULL,
    "startDate" TIMESTAMP(3),
    "endDate" TIMESTAMP(3),
    "bookId" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updateddAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "Promotion_pkey" PRIMARY KEY ("id")
);
ALTER TABLE "promotion" ADD CONSTRAINT "promotion_bookId_fkey" FOREIGN KEY ("bookId") REFERENCES "books"("id") ON DELETE RESTRICT ON UPDATE CASCADE;
```
Columns description:
| Column          | Type         | Key | Description                                                                 |
| --------------- | ------------ | --- | --------------------------------------------------------------------------- |
| `id`            | VARCHAR(191) | Primary key | Unique identifier for each order item.                              |
| `bookId`        | VARCHAR(191) | Foreign key | Identifier of the book.                                             |
| `type`          | VARCHAR(191) |             | Type of the promotion (0: Sale, 1: Popular.                         |
| `startDate`     | INTEGER      |             | Start promotion day.                                                |
| `endDate`       | INTEGER      |             | End promotion day.                                                  |
| `createdAt`     | DATETIME(3)  |             | Date and time of order promotion .                                  |
| `updatedAt`     | DATETIME(3)  |             | Date and time of last promotion update.                             |

### 11. Books_Categories

DDL command for creating `books_categories` table:

```
CREATE TABLE "book_categories" (
    "booksId" TEXT NOT NULL,
    "categoryId" TEXT NOT NULL,

    CONSTRAINT "book_categories_pkey" PRIMARY KEY ("booksId","categoryId")
);
```
Columns description:
| Column          | Type         | Key | Description                                                                 |
| --------------- | ------------ | --- | --------------------------------------------------------------------------- |
| `booksId`       | VARCHAR(191) | Foreign key | Identifier of the book.                                             |
| `categoryId`    | VARCHAR(191) | Foreign key | Identifier of the category.                                         |

### 12. References between tables

DDL command for adding foreign key constraints between tables:
```
-- CreateIndex
CREATE UNIQUE INDEX "users_email_key" ON "users"("email");

-- CreateIndex
CREATE INDEX "user_email" ON "users"("email");

-- CreateIndex
CREATE INDEX "book_slug" ON "books"("slug");

-- AddForeignKey
ALTER TABLE "books" ADD CONSTRAINT "books_authorId_fkey" FOREIGN KEY ("authorId") REFERENCES "authors"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "books" ADD CONSTRAINT "books_publisherId_fkey" FOREIGN KEY ("publisherId") REFERENCES "publishers"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "feedbacks" ADD CONSTRAINT "feedbacks_bookId_fkey" FOREIGN KEY ("bookId") REFERENCES "books"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "feedbacks" ADD CONSTRAINT "feedbacks_userId_fkey" FOREIGN KEY ("userId") REFERENCES "users"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "orders" ADD CONSTRAINT "orders_userId_fkey" FOREIGN KEY ("userId") REFERENCES "users"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "orders" ADD CONSTRAINT "orders_shipperId_fkey" FOREIGN KEY ("shipperId") REFERENCES "shippers"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "order_details" ADD CONSTRAINT "order_details_orderId_fkey" FOREIGN KEY ("orderId") REFERENCES "orders"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "order_details" ADD CONSTRAINT "order_details_bookId_fkey" FOREIGN KEY ("bookId") REFERENCES "books"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "book_categories" ADD CONSTRAINT "book_categories_booksId_fkey" FOREIGN KEY ("booksId") REFERENCES "books"("id") ON DELETE CASCADE ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "book_categories" ADD CONSTRAINT "book_categories_categoryId_fkey" FOREIGN KEY ("categoryId") REFERENCES "categories"("id") ON DELETE CASCADE ON UPDATE CASCADE;

```