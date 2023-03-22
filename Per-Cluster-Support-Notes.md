This page is primarily for **Support Stewards** to leave running notes about specific clusters we maintain. It's unstructured, so edit as you wish. Instead of leaving a note about a decision just in a freshdesk ticket, we'll summarize it here. If you are unsure about something, still write it down but just say 'I am unsure'

# University of Toronto (`utoronto`)

## Image management

We are currently responsible for helping them manage images.

Production hub image bumps are also done via config in this repository, and *not* the configurator. This is due to pre-puller hooks being enabled. The utoronto default production image is large, and the pre-puller provides a much better startup experience for this larger hub as users don't have to wait for this big image to pull when a new node is spawned. The configurator can still be used for *staging* environments, to test out new images.

## Organizational support

In general, Nathan (Academic) & Jeremy (IT) (you should find their utoronto.ca emails in Freshdesk autocomplete) are institutional points of contact and champions of our service internally. Feel free to cc them on tickets originating from others. They are also ultimately the decisionmakers.

## Exam support

Our contract also allows for them to pay us for dedicated support during exams - see https://github.com/2i2c-org/infrastructure/issues/1905

# CloudBank Hubs

These are run in partnership with CloudBank and UC Berkeley, serving community colleges in California and [HBCUs](https://en.wikipedia.org/wiki/Historically_black_colleges_and_universities). The funding / cloud credits is provided via an NSF grant. Sean Morris from UC Berkeley acts as a first point of support, although 2i2c engineers also provide support.