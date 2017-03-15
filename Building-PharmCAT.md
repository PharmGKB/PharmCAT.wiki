## Development

To update the data PharmCAT relies on:

```
> gradle updateData
```

To run this successfully, you will need to have `pharmcat.properties` in your home directory with two properties set:

* `google.user` - a Google user id (e-mail) with access to the data
* `google.key` - the private key for the Google user with access to the data



## Releasing

To build the PharmCAT distribution packages:

```
> gradle assemble
```

To build the PharmCAT fat/uber-jar:

```
> gradle shadowJar
```

