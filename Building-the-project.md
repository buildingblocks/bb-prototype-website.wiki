## Building the prototype website
### Build and watch
To build the distribution files and watch for changes:
```sh
grunt 
```
This is the default task.

### Build, watch and serve
To build the distribution files, watch for changes and serve the prototype website locally:
```sh
grunt server
```

### Build for production
To build the distribution files ready for production:
```sh
grunt deploy --dest
```
Where _dest_ is the destination you need the files copied to. This task tends to be ran on the TeamCity build server.

