Here, it's a one example for using Jooq with pattern builder.

- The id field contains the id of the todo entry.
- The creationTime field contains a timestamp which describes when the todo entry was persisted for the first time.
- The description field contains the description of the todo entry.
- The modificationTime field contains a timestamp which describes when the todo entry was updated.
- The title field contains the title of the todo entry.

The name of this relatively simple class is Todo, and it follows three principles which are described in the following:

We can create new Todo objects by using the builder pattern described. Consider a builder when faced with many constructor parameters.
The title field is mandatory, and we cannot create a new Todo object which has either null or empty title. If we try to create a Todo object with an invalid title, an IllegalStateException is thrown.
This class is immutable. In other words, all its field are declared final.

The source code of the Todo class looks as follows:

import org.apache.commons.lang3.builder.ToStringBuilder;
import org.joda.time.LocalDateTime;
import java.sql.Timestamp;

public class Todo {
    private final Long id;
    private final LocalDateTime creationTime;
    private final String description;
    private final LocalDateTime modificationTime;
    private final String title;
 
    private Todo(Builder builder) {
        this.id = builder.id;
 
        LocalDateTime creationTime = null;
        if (builder.creationTime != null) {
            creationTime = new LocalDateTime(builder.creationTime);
        }
        this.creationTime = creationTime;
 
        this.description = builder.description;
 
        LocalDateTime modificationTime = null;
        if (builder.modificationTime != null) {
            modificationTime = new LocalDateTime(builder.modificationTime);
        }
        this.modificationTime = modificationTime;
 
        this.title = builder.title;
    }
 
    public static Builder getBuilder(String title) {
        return new Builder(title);
    }
 
    //Getters are omitted for the sake of clarity.
 
    public static class Builder {
 
        private Long id;
 
        private Timestamp creationTime;
 
        private String description;
 
        private Timestamp modificationTime;
 
        private String title;
 
        public Builder(String title) {
            this.title = title;
        }
 
        public Builder description(String description) {
            this.description = description;
            return this;
        }
 
        public Builder creationTime(Timestamp creationTime) {
            this.creationTime = creationTime;
            return this;
        }
 
        public Builder id(Long id) {
            this.id = id;
            return this;
        }
 
        public Builder modificationTime(Timestamp modificationTime) {
            this.modificationTime = modificationTime;
            return this;
        }
 
        public Todo build() {
            Todo created = new Todo(this);
 
            String title = created.getTitle();
 
            if (title == null || title.length() == 0) {
                throw new IllegalStateException("title cannot be null or empty");
            }
 
            return created;
        }
    }
}

# Implementing the Repository Layer

First we have create a repository interface which provides CRUD operations for todo entries. This interface declares five methods which are described in the following:

- The Todo add(Todo todoEntry) method saves a new todo entry to the database and returns the information of the saved todo entry.
- The Todo delete(Long id) method deletes a todo entry and returns the deleted todo entry.
- The List<Todo> findAll() method returns all todo entries which are found from the database.
- The Todo findById(Long id) returns the information of a single todo entry.
- The Todo update(Todo todoEntry) updates the information of a todo entry and returns the updated todo entry.

The source code of the TodoRepository interface looks as follows:

import java.util.List;
 
public interface TodoRepository {
 
    public Todo add(Todo todoEntry);
 
    public Todo delete(Long id);
 
    public List<Todo> findAll();
 
    public Todo findById(Long id);
 
    public Todo update(Todo todoEntry);
}

Next we have to implement the TodoRepository interface. When we do that, we must follow the following rule:

All database queries created by jOOQ must be executed inside a transaction. The reason for this is that our application uses the TransactionAwareDataSourceProxy class, and if we execute database queries without a transaction, jOOQ will use a different connection for each operation. This can lead into race condition bugs.

Typically the service layer acts as a transaction boundary, and each call to a jOOQ repository should be made inside a transaction. That is why we must annotate the repository class or its methods with the @Transactional annotation.

Now that we have got that covered, we are ready to create our repository class.

# Creating the Repository Class
We can create the “skeleton” of our repository class by following these steps:

Create a JOOQTodoRepository class and implement the TodoRepository interface.
Annotate the class with the @Repository annotation. This ensures that the class is found during the classpath scan.

Add a DSLContext field to the created class. This interface acts as an entry point to the jOOQ API and we can build our SQL queries by using it.
Add a public constructor to the created class and annotate the constructor with the @Autowired annotation. This ensures that the dependencies of our repository are injected by using constructor injection.
Add a private Todo convertQueryResultToModelObject(TodosRecord queryResult) method to the repository class. This utility method is used by the public methods of our repository class. Implement this method by following these steps:
- Create a new Todo object by using the information of the TodosRecord object given as a method parameter.
Return the created object.
- The relevant part of the JOOQTodoRepository class looks as follows:

import net.petrikainulainen.spring.jooq.todo.db.tables.records.TodosRecord;
import org.jooq.DSLContext;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;
 
 
@Repository
public class JOOQTodoRepository implements TodoRepository {
 
    private final DateTimeService dateTimeService;
    private final DSLContext jooq;
 
    @Autowired
    public JOOQTodoRepository(DateTimeService dateTimeService, DSLContext jooq) {
        this.dateTimeService = dateTimeService;
        this.jooq = jooq;
    }
 
    private Todo convertQueryResultToModelObject(TodosRecord queryResult) {
        return Todo.getBuilder(queryResult.getTitle())
                .creationTime(queryResult.getCreationTime())
                .description(queryResult.getDescription())
                .id(queryResult.getId())
                .modificationTime(queryResult.getModificationTime())
                .build();
    }
}