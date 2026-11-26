# Container base images

- [RedHat Universal Base Images (RHEL UBI)](https://catalog.redhat.com/software/base-images#get-images) - Four sizes on image, Platform, Minimal, Init & Micro.
- [Suse Linux Enterprise Base Container Images (SLE BCI)](https://registry.suse.com/repositories) - Many useful base images for languages such as Python, Java, Go, Node,...
- [Debian](https://hub.docker.com/_/debian) - All of the usual release versions, each with a `-slim` version.
- [Alpine](https://hub.docker.com/_/alpine) - Based on [musl libc](https://www.musl-libc.org/) instead on the more usual [GNU C Library (glibc)](https://en.wikipedia.org/wiki/GNU_C_Library).
- Distroless - If your application is self contained, just include your application (and any dynamically linked libraries) and you're off and running.
