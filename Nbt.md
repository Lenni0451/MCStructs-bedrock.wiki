For an explanation on how to use Nbt see the [MCStructs wiki](https://github.com/Lenni0451/MCStructs/wiki/Nbt) since the bedrock implementation only has a custom NbtIO implementation.

## NbtIO
To read and write bedrock Nbt tags use the ``NbtIO`` class in the ``net.lenni0451.mcstructs_bedrock.nbt.io`` package:
````java
import net.lenni0451.mcstructs_bedrock.nbt.io.NbtIO;
...

NbtIO.BEDROCK.readFile(new File("test.nbt"), NbtReadTracker.unlimited());
````
