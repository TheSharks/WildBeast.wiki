### Shard mode is an advanced feature and is only meant for large bots, if you don't understand the Discord gateway sharding system properly, don't continue.
   
The Discord gateway allows you to split your guilds off into multiple 'shards', this way, you can balance load better and greatly increase performance.    
In shard mode, the distribution of guilds is calculated by `(guild_id >> 22) % num_shards == shard_id`. Guilds that are not on your shard will not appear on the shard list, meaning they will not show up in the `guilds` object in the ready packet, and that you won't receive any events for guilds not on your shard.   

`num_shards` must be greater than 2. (Having 1 shard is pointless as that is the default operation mode)    
`shard_id` must not exceed or be equal to `num_shards`, and should start at 0.    

To start WildBeast in shard mode, change your start-up command:
```bash
node DougBot.js --shardmode --shardcount=<num_shards> --shardid=<shard_id>
```

You need to start exactly the same amount of processes as you are requesting the gateway to propagate (`num_shards`), and `shard_id` must be unique for each process. 

[Learn more](https://github.com/hammerandchisel/discord-api-docs/issues/17)