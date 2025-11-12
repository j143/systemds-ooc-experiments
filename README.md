# systemds-ooc-experiments

OOC Framework experiments


Dataset generation

```sh
java --add-modules=jdk.incubator.vector -Xmx8g -jar target/SystemDS.jar -f .\test_matrix_vector.dml -stats
```

with OOC backend

```sh
java --add-modules=jdk.incubator.vector -Xmx8g -jar target/SystemDS.jar -f .\test_matrix_vector.dml -stats -ooc
```

with CP backend

```sh
java --add-modules=jdk.incubator.vector -Xmx8g -jar target/SystemDS.jar -f .\test_matrix_vector.dml -stats
```
