In this hackathon, I tried to implement my SUIT manifest parser on [OP-TEE](https://github.com/OP-TEE).

1. I checked an interoperability that my SUIT parser can parse latest [manifest generator](https://github.com/ARMmbed/suit-manifest-generator)'s manifest files on Ubuntu.

2. I built my SUIT parser on OP-TEE and confirmed that it works without problems.
I touched OP-TEE for the first time, but it was fun.
In this TA (my SUIT parser) implementation, there were few external libraries, so there were few problems.
However, if the number of external libraries increases, I think that TA build will be hard work.

![test](https://user-images.githubusercontent.com/57828275/74840728-d4336c00-536a-11ea-883f-cab411bca33a.png)

Yuichi Takita