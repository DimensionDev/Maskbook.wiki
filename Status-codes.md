# Abstract

Status codes may be used throughout the entire system in order to provide a solid debugging experience.

This article includes a list of status code ranges which are allocated to different components.

# Macro Ranges

From | To | Component
---- | -- | ---------
0 | 999 | Reserved range for HTTP status codes
1000 | 2999 | Dashboard Internal
3000 | 3399 | Misakanet Imouto Management
3400 | 3799 | Misakanet Routine Synchronization
3800 | 3999 | Misakanet Miscellaneous
4000 | 6999 | P2P Communication Infrastructure
7000 | 9999 | Unallocated
10000 | 79999 | Unallocated
80000 | 300000 | SNS-specific codes
300000 | - | Unallocated

# See also

- [[Status codes/Micro Ranges]]