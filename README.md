# Parking Control com Spring Security
> 📘 Repositório de estudo · vídeo-aula da Michelli Brito · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Criando uma API utilizando os métodos CRUD, através de vídeo da Michelli Brito

## O que pratiquei aqui
- CRUD de vagas de estacionamento (`ParkingSpotController`, `ParkingSpotDto` com Bean Validation)
- Spring Security: `UserDetailsServiceImpl`, `WebSecurityConfig` e papéis (`RoleModel`, `RoleName`, `@ManyToMany`)
- Duas versões da configuração de segurança (`WebSecurityConfig` e `WebSecurityConfigV2`)

## Stack
- Java 11 · Spring Boot 2.7.4 · Spring Data JPA · Spring Security · PostgreSQL · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `parking_control_db` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/api/parkingcontrol/config/security/WebSecurityConfig.java`](src/main/java/com/api/parkingcontrol/config/security/WebSecurityConfig.java) — configuração de segurança
- [`src/main/java/com/api/parkingcontrol/controller/ParkingSpotController.java`](src/main/java/com/api/parkingcontrol/controller/ParkingSpotController.java) — endpoints
- [`src/main/java/com/api/parkingcontrol/config/security/UserDetailsServiceImpl.java`](src/main/java/com/api/parkingcontrol/config/security/UserDetailsServiceImpl.java) — carrega usuários do banco

## O que eu faria diferente hoje
- Usar Spring Security com JWT e senha com BCrypt, e guardar segredos em variáveis de ambiente.
- Cobrir com testes JUnit 5 + Mockito (e Testcontainers para o banco), em vez de testar só chamando a API na mão.
