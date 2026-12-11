## 1. The [] trap

Using index_[name] would add a missing name to the map with value 0 and treat that person as vertex 0.

## 2. Two shortest paths

My program prints Kai -> Luz -> Milo -> Nia. This is because new neighbors are added to the front, so BFS reaches Luz first and uses that path.

## 3. BFS or DFS

BFS is used because it finds the shortest path. DFS could follow a longer path before finding a shorter one. For example, DFS could take A -> B -> C -> D instead of the shorter A -> E -> D.

## 4. Big O

degreesOfSeparation is O(V + E). Loading is O(P + F) on average because unordered map lookups are O(1). If all names are in one bucket, lookups can become O(P). This would make loading O(P^2 + FP).

## 5. Double pointers

Both adj_ and choices_ are arrays of pointers. choices_ points to Scenes, while adj_ points to linked lists of neighbors. adj_ is based on vertex capacity because each vertex needs one adjacency list.

## 6. My network

My network uses characters from the anime Jujutsu Kaisen  and has two separate friend groups. Yuji and Shoko were 10 degrees apart, Gojo was suggested to Yuji with 2 mutual friends, and the program found 2 groups. I did not expect Yuji and Shoko to be as far apart as they were.

## Hash Report

Sample network:
Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 2: ## Dani Ivan
Bucket 5: ## Ben Eli
Bucket 6: # Gus
Bucket 7: # Omar
Bucket 11: # Kai
Bucket 15: ## Hana Priya
Bucket 16: ### Fatima Jade Nia
Bucket 17: ## Ava Milo
Bucket 21: # Luz
Bucket 26: # Cruz
Bucket 27: # Quinn
Longest chain: 3

My own network:
Names: 16
Buckets: 29
Load factor: 0.551724
Bucket 1: # Nobara
Bucket 3: # Yuji
Bucket 5: # Megumi
Bucket 13: ### Choso Shoko Jogo
Bucket 14: # Sukuna
Bucket 18: # Hanami
Bucket 20: # Todo
Bucket 22: # Panda
Bucket 25: # Toge
Bucket 26: ### Gojo Maki Mahito
Bucket 27: # Nanami
Bucket 28: # Yuta
Longest chain: 3

Before the rehashing, there were 29 names, 29 buckets, and the load factor was 1. Adding one more name resulted in 30 names, 59 buckets, and a load factor of 0.508475. What happened was rehashing. Adding that extra name would have made the load factor greater than 1. To prevent that, a larger bucket array was created and the names were redistributed. 