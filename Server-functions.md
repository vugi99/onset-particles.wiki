## particles need to be Loaded BEFORE your package and imported in your script with
```
local particles = ImportPackage("particles")
```

## Functions

### GetTemporaryParticleName(particleid)
* particleid : The index of the particle in the TemporaryParticles table in the config file
#### Returns the particle name

### GetLoopParticleName(particleid)
* particleid : The index of the particle in the LoopParticles table in the config file
#### Returns the particle name

### IsLoopParticleStreamedForPlayer(id, player)
* id : id of the particle returned by CreateLoopParticle function
* player : the player
#### Returns true or false

### CreateTemporaryParticle(pid, x, y, z, rx, ry, rz, sx, sy, sz)
* pid : The index of the particle in the TemporaryParticles table in the config file
* x, y, z : particle location
* rx, ry, rz : particle rotation
* sx, sy, sz : particle size
#### Returns true on success, false on error

### CreateTemporaryParticleAttached(attach_type, attachid, pid, relx, rely, relz, rx, ry, rz, sx, sy, sz)
* attach_type : [Attach types](https://dev.playonset.com/wiki/AttachType)
* attachid : The identifier of the other entity you want to attach to.
* pid : The index of the particle in the TemporaryParticles table in the config file
* relx, rely, relz : relative location
* rx, ry, rz : relative rotation
* sx, sy, sz : relative size
#### Returns true on success, false on error

### CreateLoopParticle(pid, x, y, z, rx, ry, rz, sx, sy, sz)
* pid : The index of the particle in the LoopParticles table in the config file
* x, y, z : particle location
* rx, ry, rz : particle rotation
* sx, sy, sz : particle size
#### Returns the LoopParticle id, false on error

### CreateLoopParticleAttached(attach_type, attachid, pid, relx, rely, relz, rx, ry, rz, sx, sy, sz)
* attach_type : [Attach types](https://dev.playonset.com/wiki/AttachType)
* attachid : The identifier of the other entity you want to attach to.
* pid : The index of the particle in the LoopParticles table in the config file
* relx, rely, relz : relative location
* rx, ry, rz : relative rotation
* sx, sy, sz : relative size
#### Returns the LoopParticleAttached id, false on error

### DestroyLoopParticle(id)
* id : id of the particle returned by CreateLoopParticle function
#### Returns true on success, false on error

### DestroyAttachedLoopParticle(id)
* id : id of the particle returned by CreateLoopParticleAttached function
#### Returns true on success, false on error
