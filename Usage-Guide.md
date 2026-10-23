This page is a short digest of the material primarily found in the [Features](https://github.com/Bugfunbug/LinearReader/wiki/Features) page of this wiki. Its goal is to help one decide how to get the most out of LinearReader in the way that suits their needs best.

# It Just Works
LinearReader is primarily designed to work automatically when it comes to most of its features. Therefore, manual tuning of values is unnecessary for a majority of the time. Additionally, the default config values were set to reasonable values for normal gameplay. If there are certain reasons for which you need to change the config values, then please see the [Config](https://github.com/Bugfunbug/LinearReader/wiki/Config) page for more information on the pros and cons of every config value.

When you install LinearReader, everything will just work naturally. Any `.mca` files found will be converted, new regions explored will be saved to `.linear`, backups will be created automatically, and LinearReader will automatically balance its active systems. Systems such as [Recompression](https://github.com/Bugfunbug/LinearReader/wiki/Features#recompression) will also run automatically when LinearReader decides it is appropriate.

> [!Important]
> Automatic recompression will rarely run on a singleplayer world, since the world cannot be open while no player is online.

> [!Note]
> LinearReader does not create the smallest possible files during active gameplay. For explanation, see the [Compression System](https://github.com/Bugfunbug/LinearReader/wiki/Features#compression-system) section of the [Features](https://github.com/Bugfunbug/LinearReader/wiki/Features) page.

The following sections are three basic goals for saving storage:

# Reducing World Size Without Deleting Chunks
LinearReader is meant for those who would like to keep all of the chunks they've explored without having those chunks consume large amounts of storage. LinearReader can reduce the region files by around 50-60% compared to vanilla Minecraft. Just having LinearReader installed will already help you out a lot.

If you really want to push the storage savings to their limit, you can run [manual recompression](https://github.com/Bugfunbug/LinearReader/wiki/Features#manual-recompression) whenever the server is not busy by running the [`afk-compress`](https://github.com/Bugfunbug/LinearReader/wiki/Commands) command. Another way to significantly reduce the storage footprint of Minecraft with LinearReader installed is to disable backups, since the backup files are practically just a copy of the currently in-use region files. However, this means that were a region file to get corrupted, there would be no backup file to restore from. **Disable backups at your own risk**.

# Reducing World Size With Deleting a Few Chunks
The only difference between this goal and the above goal is the use of LinearReader's built-in [chunk pruning system](https://github.com/Bugfunbug/LinearReader/wiki/Features#chunk-pruning). LinearReader's chunk pruner has very strict rules for what it is allowed to delete, **and therefore it does not save much storage space**, although it does depend on the world. The chunk pruner mainly searches for chunks that it deems to have been loaded when a player quickly passed by.

You can run the [`prune-chunks`](https://github.com/Bugfunbug/LinearReader/wiki/Commands#prune-chunks) command to see which chunks are eligible for pruning, and then afterwards confirm the pruning if desired.

> [!Note]
> After chunk pruning, it is smart to run the [`sync-backups`](https://github.com/Bugfunbug/LinearReader/wiki/Commands#sync-backups) command in order to delete the backups for the chunks that were just pruned away.

# Reducing World Size With Deleting Chunks
If you desire to save as much storage space as possible (while using LinearReader), then your best bet is to use another chunk deleting system (such as [MCASelector](https://github.com/querz/mcaselector) or the like) and to then take the result and use LinearReader with it. This is because LinearReader is not meant to save storage space by deleting chunks, it is meant to save the chunks but by compressing them further than Minecraft does. Programs like [MCASelector](https://github.com/querz/mcaselector) approach the issue from the opposite direction, instead of changing how the region files are compressed they remove the empty, unneeded chunks in your world. Together, they could save a lot of space.

To learn how to convert your `.linear` files to `.mca` for use in external programs, see the section on the [export system](https://github.com/Bugfunbug/LinearReader/wiki/Features#export-system) in the [Features](https://github.com/Bugfunbug/LinearReader/wiki/Features) page.