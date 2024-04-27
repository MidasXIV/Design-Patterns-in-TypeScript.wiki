<p>
  <h1 align="center">Iterator Pattern</h1>
</p>

> The iterator pattern is a behavioral design pattern that allows you to traverse a collection of objects without exposing its underlying representation. It's useful when you need to iterate over a complex data structure, such as a list or a tree, without having to modify the underlying structure.

Think of the iterator pattern when you're working with complex data structures and need to iterate over them in a specific way. For example, when you're working with a large dataset and need to process each item in a specific order, or when you're working with a hierarchical data structure and need to traverse it recursively.

***

### The easiest way to understand the intent of the Iterator pattern is to look at examples of where it is useful.

The iterator pattern is commonly used when working with a database, you might use an iterator to iterate over a large dataset without having to load the entire dataset into memory. 

Before we jump into a practical example it is necessary to understand why we need an iterator to traverse a complex data structure. 

**Decoupling / Improved maintainability / Abstraction / Flexibility:** The iterator is decoupled from the specific implementation of the data structure, making it easier to change the data structure or switch to a different implementation. We can store our data as an array or a linked list or anything else, it doesn't matter as the iterator provides an abstraction layer between the data structure and the code that uses the data, making it easier to switch between different implementations. As the iterator is responsible for traversing through the data and the rest of system is unaffected. The iterator makes it easier to modify or replace the data structure without affecting the code that uses the data.

For example, imagine you're working on a project that requires you to iterate over a large dataset. You might start by using an array to store the data, but later decide to switch to a more efficient data structure like a linked list. By using an iterator that hides the underlying representation of the collection, you can switch between these different implementations without having to modify the iterator code.

**Code Example:**
```java
// Playlist interface
public interface Playlist {
    Iterator<Song> iterator();
}

// Song class
public class Song {
    private String title;
    private String artist;

    public Song(String title, String artist) {
        this.title = title;
        this.artist = artist;
    }

    public String getTitle() {
        return title;
    }

    public String getArtist() {
        return artist;
    }
}

// Iterator class
public class PlaylistIterator implements Iterator<Song> {
    private Playlist playlist;
    private Iterator<Song> innerIterator;

    public PlaylistIterator(Playlist playlist) {
        this.playlist = playlist;
        this.innerIterator = playlist.iterator();
    }

    public boolean hasNext() {
        return innerIterator.hasNext();
    }

    public Song next() {
        return innerIterator.next();
    }

    public void remove() {
        innerIterator.remove();
    }
}

// Playlist implementation
public class SimplePlaylist implements Playlist {
    private List<Song> songs;

    public SimplePlaylist() {
        songs = new ArrayList<>();
    }

    public Iterator<Song> iterator() {
        return new PlaylistIterator(this);
    }

    public void addSong(Song song) {
        songs.add(song);
    }
}
```
In this example, the `PlaylistIterator` class implements the iterator pattern, providing a way to iterate over the songs in a playlist. The `SimplePlaylist` class implements the `Playlist` interface, providing a simple implementation of a playlist that uses an array to store songs. The `PlaylistIterator` class is decoupled from the specific implementation of the playlist data structure, making it easier to switch to a different implementation or modify the playlist data structure. 

***


**Steps to implementing the said pattern in TypeScript:**

1. Define an interface for the iterator, which will specify the methods that the iterator will implement.
```typescript
interface Iterator<T> {
  next(): T | undefined;
  hasNext(): boolean;
  remove(): void;
}
```

2. Create a class that implements the iterator interface, which will contain the logic for iterating over the collection.
```typescript
class MyIterator<T> implements Iterator<T> {
  private collection: T[];
  private index: number;

  constructor(collection: T[]) {
    this.collection = collection;
    this.index = 0;
  }

  next(): T | undefined {
    if (!this.hasNext()) {
      return undefined;
    }
    const item = this.collection[this.index];
    this.index++;
    return item;
  }

  hasNext(): boolean {
    return this.index < this.collection.length;
  }

  remove(): void {
    if (!this.hasNext()) {
      throw new Error("Cannot remove from an empty iterator");
    }
    this.collection.splice(this.index - 1, 1);
  }
}
```

3. Implement the `next()` method, which will return the next item in the collection.
4. Implement the `hasNext()` method, which will check if there are more items in the collection.
5. Implement the `remove()` method, which will remove the current item from the collection.

Here's an example implementation in TypeScript:

**How it works:**
The iterator pattern works by providing a way to iterate over a collection of objects without exposing the underlying representation of the collection. The iterator class implements the `next()` method, which returns the next item in the collection, and the `hasNext()` method, which checks if there are more items in the collection. The `remove()` method is used to remove the current item from the collection.

**When to use it over other patterns:**
Use the iterator pattern when you need to iterate over a complex data structure and don't want to expose the underlying representation of the data structure. The iterator pattern is particularly useful when working with large datasets or hierarchical data structures.



