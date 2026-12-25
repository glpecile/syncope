# Replay a 57 ms flicker

The film uses the three crops from Syncope’s first finding in a simulator recording. The opening replays their timing at 60 fps. The timestamps on screen come from the original recording.

To render with [Bloodshot](https://github.com/anomalyco/bloodshot) at fcfc2446, run these commands from its checkout with Syncope in a sibling directory. The source has a .txt suffix to keep it out of the CLI build.

```sh
./scripts/bloodshot setup
mkdir -p target
cp ../syncope/demo/flash.png target/syncope.png
cp ../syncope/demo/syncope.blood.txt src/examples/flagship/syncope.blood
./scripts/bloodshot verify syncope
./scripts/bloodshot render syncope target/syncope.mp4
```
