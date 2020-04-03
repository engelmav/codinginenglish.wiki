```bash
meteor build --server http://localhost:3000 --directory $PWD/bundle
ROOT_URL=http://localhost:3000 MONGO_URL=mongodb://db:27017/meteor node main.
```