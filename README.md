# Exp-04-Spring-Boot-with-REST-API-and-Hibernate-Integration
### REG NO - 212224040003

### DATE 3 - 12 -2026

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM:
Create Spring Boot project with dependencies:

Spring Web

Spring Data JPA

H2 or MySQL Database

Configure application.properties with DB connection and JPA settings.

Create Movie entity with fields like id, title, genre, rating, and year.

Create MovieRepository interface extending JpaRepository.

Create MovieController to define REST endpoints for CRUD operations:
```

GET /movies

GET /movies/{id}

POST /movies

PUT /movies/{id}

DELETE /movies/{id}

```
## PROGRAM CODE (Main Files):
```
### application.properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
### Movie.java

@Entity
public class Movie {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String genre;
    private int year;
    private double rating;

    // Getters and Setters
}
```
### MovieRepository.java
```
java
Copy
Edit
public interface MovieRepository extends JpaRepository<Movie, Long> {}
```
### MovieController.java
```
@RestController
@RequestMapping("/movies")
public class MovieController {
    @Autowired
    private MovieRepository repo;

    @GetMapping
    public List<Movie> getAllMovies() {
        return repo.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Movie> getMovieById(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return repo.save(movie);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Movie> updateMovie(@PathVariable Long id, @RequestBody Movie movieDetails) {
        return repo.findById(id).map(movie -> {
            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());
            return ResponseEntity.ok(repo.save(movie));
        }).orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMovie(@PathVariable Long id) {
        return repo.findById(id).map(movie -> {
            repo.delete(movie);
            return ResponseEntity.ok().build();
        }).orElse(ResponseEntity.notFound().build());
    }
}
```

### OUTPUT
### POST
<img width="1561" height="952" alt="Screenshot 2026-12-03 222344" src="https://github.com/user-attachments/assets/2a5e1543-e026-4daa-8285-b2ce874f32c6" />

### GET
<img width="1574" height="982" alt="Screenshot 2026-12-03 222405" src="https://github.com/user-attachments/assets/c70fac0f-0d2c-4871-b97b-0e162485cfbf" />

### GET ID
<img width="1599" height="960" alt="Screenshot 2026-12-03 222428" src="https://github.com/user-attachments/assets/4c6ecb9c-3bce-4dd9-b7ed-d14cae8fd5c7" />

### PUT
<img width="1599" height="960" alt="Screenshot 2026-12-03 222428" src="https://github.com/user-attachments/assets/4f582b71-c044-4751-8d3e-c83afdab0f5d" />

### DELETE
<img width="1579" height="946" alt="Screenshot 2026-12-03 222442" src="https://github.com/user-attachments/assets/a2056b05-a993-43d8-b85f-b2154df2b486" />

### H2 CONSOLE
<img width="1588" height="963" alt="Screenshot 2026-12-03 222727" src="https://github.com/user-attachments/assets/b3998c0b-2242-4a4b-8224-279b5d1346df" />

### RESULT
Successfully developed the Spring Boot Movie Management application using Spring Web, Spring Data JPA and H2 Database, and verified the Movie table and database connectivity through H2 Console. CRUD operations (POST, GET, PUT and DELETE) were tested using Postman.
