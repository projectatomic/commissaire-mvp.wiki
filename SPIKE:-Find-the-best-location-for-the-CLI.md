# Background

The CLI for commissaire needs to a  plan as to where it should developed and how it should be called. Currently ```commctl``` exists as a very basic CLI that is specific only to commissaire. However, it's been brought up that the CLI might make sense to live elsewhere or be executed in a different way.

**Goals**:

- Decide upon the proper place for the commissaire CLI command to be developed
- Decide upon how the command should be called

# Options

## 1. ```commctl``` As a Standalone

This option would continue the current strategy. ```commctl``` would be the one true way to execute commands in commissaire.

### Pros
- Location of CLI development stays the same
- Single point of development for CLI
- Does not require following any other CLI patterns (IE: trying to feel like ```atomic``` or ```kubectl```)
- Does not require the ```atomic``` command

### Cons
- Yet another command that an Atomic administrator will need to know


## 2. ```commctl``` With a Pass Through In ```atomic```

This option would continue with ```commctl``` development but add a pass through from the ```atomic``` command. It would also need to follow the same patterns as the ```atomic``` command. This could be done in two phases: make ```commctl``` similar to ```atomic```, add pass through in follow on work.

This could be implemented either as a literal pass through to the binary or as an import of the ```commctl``` parser followed by using it in an ```atomic``` subparser.


### Pros
- Location of **main** CLI development stays the same
- Does not require the ```atomic``` command
- Simplified use for administrators
- More eyes on changes

### Cons
- Requires more coding work (adding pass through to ```atomic```. Keeping both in sync.)
- Would need to follow CLI patterns in ```atomic```


## 3. All within ```atomic```

This option would move all functionality for commissaire CLI into the ```atomic``` command.

### Pros
- Single point of development for CLI
- Simplified use for administrators
- More eyes on changes

### Cons
- commissaire itself would be CLI-less by default (administrators would use ```curl``` or another http client)


## 4. No dedicated command

This option would move all functionality for commissaire CLI and expect users to use an http client.

### Pros
- Least amount of development work
- Would help expose the calls directly to users

### Cons
- Not user friendly
- Harder to document since different clients have different command line switches
- Harder to debug user problems

# If ```commctl``` continues to live
If ```commctl``` continues to live it should be split out from the main ```commissaire``` source. There will be use cases where someone will want to install the client but not want to install the server.

# References
- [Trello Card](https://trello.com/c/HMRsdi4L/136-spike-multi-host-mgr-find-best-cli-location-for-atomic-multi-host-manager)
- [Atomic "Issue"](https://github.com/projectatomic/atomic/issues/329)
