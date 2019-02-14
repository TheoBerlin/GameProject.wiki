All particles are held by their respective emitters. Any particle spawned will start with selected values by the emitter.

## Creating and linking emitter
Create an emitter object were relevant and link it to the particleManager

```
ParticleEmitter emitter;
ParticleManager.addEmitter(&emitter);
```

## Running emitter(s)
All updating of emitters and particles are done by calling particle managers update and should be done every logic frame.
Emitters can be activated by calling "playEmitter(float)" giving it a duration you want it to be active. By giving it 0 as a duration it will start looping emission.

```
logicUpdate() {
ParticleManager.update(dt);
}

......

emitter.playEmitter(0.1f) //Will fire particles for 0.1 seconds
emitter.playEmitter(0) // Will fire particles indefinitely
```
