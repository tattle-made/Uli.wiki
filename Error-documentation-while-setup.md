## Documenting some common error while setting up Uli locally

### 1) Database Connection Refused

The solution to this is change the `mysql` version in the `docker-compose.yml` file to `8.0.33`. 
so the container `db` should now look like this

NOTE - make sure you have first deleted the `~/data/ogbv_plugin/`

```yml
  db:
    image: "mysql:8.0.33"
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root_pw
      MYSQL_USER: tattle
      MYSQL_PASSWORD: tattle_pw
      MYSQL_DATABASE: uli_dev
    ports:
      - 3306:3306
    volumes:
      - "~/data/ogbv_plugin/db:/var/lib/mysql"
```