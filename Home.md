The basic idea of this project is simple: you provide something (anything—text, image, JSON, etc., as long as it doesn’t exceed a certain size limit) to the remainder-db and specify an interval, such as 1 hour or 1 week. The remainder-db will then notify you once the specified interval has passed.

This is essentially a message broker with an interval. Similar systems already exist, such as Redis, which allows you to store data against a key and set a timeout. You can subscribe to timeout events, and Redis will notify you once the timeout occurs. There may be other databases that offer similar functionality.

The main motivation for this project is personal learning. If my prediction is correct, it will push me to learn many things—optimizations, distributed systems, file systems, benchmarking, and, most importantly, how to build an ecosystem where multiple components work together seamlessly.

I began with the Wiki because, honestly, I’m a bit intimidated by a project of this scale. Writing down an initial design gives me a high-level view of the areas I should focus on first.

I’m really hoping for the best!