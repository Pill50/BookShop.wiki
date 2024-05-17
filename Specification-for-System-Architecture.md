## System Architecture

![System Architecture](https://github.com/Pill50/BookShop/assets/70811800/6d121dd7-9548-476a-b3d3-d50ba652ba63)

### I divide the system architecture into 3 main components: client, server and database
- For users, the app executes in a stream from frontend <-> server <-> Database
- For admin, I apply the MVC model and use handlebars as a template engine on the server side to render the interface.

### Technology in each part
- Client: ReactJS, TailwindCSS, Redux Toolkit, Typescript, Docker
- Server: NestJS, Handlebars, JWT Token, Node Mailer, GraphQL, Prisma, Argon2, Docker
- Database: PostgreSQL
- Third Party: Cloudinary (Store Image Service), Firebase (OAuth Service)


