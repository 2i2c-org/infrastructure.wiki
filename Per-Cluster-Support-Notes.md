This page is an unstructured list of notes about specialized configuration for we maintain.

# University of Toronto (`utoronto`)

## Image management

We are currently responsible for helping them manage images.

Production hub image bumps are also done via config in this repository, and *not* the configurator. This is due to pre-puller hooks being enabled. The utoronto default production image is large, and the pre-puller provides a much startup experience for this larger hub as users don't have to wait for this big image to pull when a new node is spawned.

