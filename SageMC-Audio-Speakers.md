Using speakers inside your world.

## Creating a new speaker:
```
/sageaudiomc speaker create <url>
```
> This creates a new speaker, which you can place on the floor. After this, audio volume is determined by the distance between the speaker and the relevant player.

You need the following to make the command work:
- [Media File](https://github.com/SageMC-Development/SageMC-Docs/wiki/SageMC-Audio-Media)

​
## Viewing nearby speakers:
```
/sageaudiomc speaker menu
```
> This will display all nearby speakers, from here you can:
> - Teleport to speakers.
> - Change the volume.
> - Remove speakers.
> - View speaker information.

​
## Cleaning up speakers:
```
/sageaudiomc speaker gc
```
> This will check all speakers in the server to see if they are still present.
> With this, for example, bugging speakers can be removed thanks to, for example, a WorldEdit action.
> - Only accessible to a team member