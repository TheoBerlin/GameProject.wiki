All particles are held by their respective emitters. Any particle spawned will start with selected values by the emitter.

## Creating and linking emitter
Create an emitter object were relevant and link it to the particleManager

```
ParticleEmitter emitter;
ParticleManager.addEmitter(&emitter);
```

## Running emitter(s)

```
logicUpdate() {
ParticleManager.update(dt);
}
......
emitter.playEmitter(0.1f) //Will fire particles for 0.1 seconds
emitter.playEmitter(0) // Will fire particles indefinitely
```
