## 1. The [] trap

Using index_[name] would add a missing name to the map with value 0 and treat that person as vertex 0.

## 2. Two shortest paths

My program prints Kai -> Luz -> Milo -> Nia. This is because new neighbors are added to the front, so BFS reaches Luz first and uses that path.

## 3. BFS or DFS

BFS is used because it finds the shortest path. DFS could follow a longer path before finding a shorter one.

## 4. Big O

degreesOfSeparation is O(V + E). Loading is O(P + F) on average because unordered map lookups are O(1). If all names are in one bucket, lookups can become O(P).

## 5. Double pointers

Both adj_ and choices_ are arrays of pointers. choices_ points to Scenes, while adj_ points to linked lists of neighbors. adj_ is based on vertex capacity because each vertex needs one adjacency list.

## 6. My network

My network uses characters from the anime Jujutsu Kaisen  and has two separate friend groups. Yuji and Shoko were 10 degrees apart, Gojo was suggested to Yuji with 2 mutual friends, and the program found 2 groups. I did not expect Yuji and Shoko to be as far apart as they were.