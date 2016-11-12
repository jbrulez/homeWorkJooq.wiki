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

