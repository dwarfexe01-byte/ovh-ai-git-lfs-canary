# OVH Git LFS version and RCE canary

This fixture checks CVE-2026-105803 using a harmless custom transfer adapter.
On a vulnerable Git LFS client the adapter makes one marker-only HTTPS request,
writes no target data, and returns an error instead of transferring an object.
