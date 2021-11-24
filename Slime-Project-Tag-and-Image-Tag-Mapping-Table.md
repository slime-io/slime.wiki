

**说明**

部署时，组件的完整镜像信息=Image Registry:Image Tag，建议选择对应组件最新的tag（根据每行的Update Date）。



**样例**（此处以2021/10/18最新镜像为例）

假如需要部署slime-boot，查表可知，slime-boot最新的镜像是 docker.io/slimeio/slime-boot:v0.2.3-5bf313f。 在对应的yaml文件中替换镜像信息即可。考虑到国内镜像加速的需要，我们将镜像也同步到了阿里云（registry.cn-hangzhou.aliyuncs.com）。





**Instruction**

When deploying, the total image info of component = Image Registry:Image Tag. We suggest choosing the newest image tag (according to the Update Date of each line).



**Example** (Here we use the latest image at 2021/10/18 as an example) 

Supposing we want to deploy slime-boot, according to the two tables below, the newest image of slime-boot is docker.io/slimeio/slime-boot:v0.2.3-5bf313f. Then replace the image in the yaml file. If you have difficulty to pull image from docker.io, try registry.cn-hangzhou.aliyuncs.com.





| Slime-boot Image Registry                            | Lazyload Image Registry                                  | Limiter Image Registry                                  | Plugin Image Registry                                  | Global-Pilot Image Registry                     | Global-Sidecar Image Registry                     |
| ---------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------- | ------------------------------------------------- |
| docker.io/slimeio/slime-boot                         | docker.io/slimeio/slime-lazyload                         | docker.io/slimeio/slime-limiter                         | docker.io/slimeio/slime-plugin                         | docker.io/slimeio/pilot                         | istio/proxyv2                                     |
| registry.cn-hangzhou.aliyuncs.com/slimeio/slime-boot | registry.cn-hangzhou.aliyuncs.com/slimeio/slime-lazyload | registry.cn-hangzhou.aliyuncs.com/slimeio/slime-limiter | registry.cn-hangzhou.aliyuncs.com/slimeio/slime-plugin | registry.cn-hangzhou.aliyuncs.com/slimeio/pilot | registry.cn-hangzhou.aliyuncs.com/slimeio/proxyv2 |




| Slime Project Tag | Slime-boot Image Tag | Lazyload Image Tag | Limiter Image Tag | Plugin Image Tag | Global-Pilot Image Tag | Global-Sidecar Image Tag |Update Date |
| ----------------- | -------------------- | ------------------ | ----------------- | ---------------- | --------------- |----------- |----------- |
| v0.2.3            | v0.2.3-d808438       | v0.2.6-d808438     | v0.2.3-d808438    | v0.2.3-d808438   | global-pilot-v0.0.2-a85b00 | 1.3.0 | 2021-09-28 |
|                   | v0.2.3-5bf313f       |                    |                   |                  | globalPilot-7.0-v0.0.3-713c611962 | 1.7.0 | 2021-10-18 |
|                   |  |                    |                   |                  |  |                 |  |
|                   |                      |                    |                   |                  |                 |                 |            |
|                   |                      |                    |                   |                  |                 |                 |            |
|                   |                      |                    |                   |                  |                 |                 |            |
|                   |                      |                    |                   |                  |                 |                 |            |

