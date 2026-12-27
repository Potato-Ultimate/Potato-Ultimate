<img src="./assets/cover.svg" width="100%" alt="Potato-Ultimate · Lakshyaraj Mandloi · Backend developer interested in distributed systems">

I'm **Lakshya**, a Chemical Engineering student at **IIT Guwahati**. I build backends with **Java and Spring Boot**. One of my favourite ways to test them is to take a piece away.

## <img src="./assets/storage.svg" width="30" alt=""> Distributed File Storage System

**Can I still download the whole file if one node loses a chunk?**

My prototype splits uploads into **1 MiB chunks** and saves each chunk in two places. Three local folders simulate storage nodes. PostgreSQL tracks where each copy lives.

<img src="./assets/replica.svg" width="100%" alt="Part 2 is missing from Node 2. The download reads its replica from Node 3 and rebuilds the file.">

In a local test of the split and merge logic, the rebuilt **3 MiB** file matched the original byte for byte. Removing both copies of part 2 made the merge stop and identify the missing part.

[View project](https://github.com/Potato-Ultimate/distributed-file-storage-system) &nbsp;·&nbsp; [Chunk placement](https://github.com/Potato-Ultimate/distributed-file-storage-system/blob/main/DFSS/src/main/java/com/Distributedsystem/DFSS/algorithms/ChunkAlgorithm.java#L68-L125) &nbsp;·&nbsp; [Replica lookup](https://github.com/Potato-Ultimate/distributed-file-storage-system/blob/main/DFSS/src/main/java/com/Distributedsystem/DFSS/algorithms/MergeAlgorithm.java#L37-L67)

## <img src="./assets/tools.svg" width="30" alt=""> My toolkit

**Languages** &nbsp; `Java 21` `C++` `Python`<br>
**Backend** &nbsp; `Spring Boot` `Spring Data JPA` `Hibernate`<br>
**Databases** &nbsp; `PostgreSQL` `MongoDB`<br>
**Tools** &nbsp; `Git` `Linux` `Maven` `VS Code`

I'm exploring **Apache Kafka** and **Redis**, especially how to handle retries and keep cached data fresh.

## <img src="./assets/headphones.svg" width="30" alt=""> After hours

<a href="https://github.com/Potato-Ultimate/Donut/blob/main/donut.cpp"><img align="right" src="./assets/donut.svg" width="138" alt="A rotating ASCII donut rendered with the projection and shading from my C++ code"></a>

I use C++ for competitive programming and the occasional graphics experiment. [donut.cpp](https://github.com/Potato-Ultimate/Donut/blob/main/donut.cpp) draws a spinning 3D donut in the terminal.

When two points land in the same spot, a depth buffer keeps the closer one. Its brightness decides whether you see a dot, a hash or something in between.

<br clear="right">

<details>
<summary>Watch the contribution snake</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Potato-Ultimate/Potato-Ultimate/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" src="https://raw.githubusercontent.com/Potato-Ultimate/Potato-Ultimate/output/github-contribution-grid-snake.svg" alt="A snake traces my GitHub contributions">
</picture>

[Open the GIF](https://raw.githubusercontent.com/Potato-Ultimate/Potato-Ultimate/output/github-contribution-grid-snake.gif)

</details>
