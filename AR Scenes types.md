# AR Scenes types
 

| Form value | Type| Description |
| -------- | -------- | -------- |
| 1 | VIP     | Video Inside Picture     |
| 2 | VAAP     | Video aside anchored Picture     |
| 3 | VAAMP     | Video aside anchored Multiple Picture     |
| 4 | PORTAL     | [Portal](/wiki/Portal)    |
| 5 | PIV     | Picture inside Video   |
| 6 | PSIV     | Pictures inside Video     |
| 7 | 3D     | 3D Scene    |
| 8 | GPS     | GPS Scene    |


Picture 						Video


| AR Type| 1| 2 | 3 | 4 | 5 | 6 | 7 |
| -------- | -------- | -------- |-------- | -------- | -------- |-------- | -------- |
| AR Label| Video inside Picture| Video aside anchored picture | Video aside anchored with multiple pictures | Portal | Picture inside Video |Pictures inside Video | 3D Scene |
| **Picture**| |  |  |  |  |  |  |
| Width| 100% | meters | meters |  | meters | meters | meters |
| Height| 100% | meters | meters |  | meters | meters | meters |
| X| no| no | no |  | yes | yes | yes |
| Y| no | no | no |  | yes | yes | yes |
| Z| 0 | 0 | 0 |  | 0 | 0 | yes |
| position| no | no | no |  | yes | yes | yes |
| rotation| no | no | no |  | no | no | no |
| **Video**| |  |  |  |  |  |  |
| Width| meters | meters | meters |  | 100% | 100% | meters |
| Height| meters | meters | meters |  | 100% | 100% | meters |
| X| yes | yes | yes |  | no | no | yes |
| Y| yes | yes | yes |  | no | no | yes |
| Z| 0 | 0 | 0 |  | 0 | 0 | yes |
| position| no | yes | yes |  | no | no | yes |
| rotation| no | no | no |  | yes | yes | yes |
-----
|![State Form edit](https://git.pulsar113.org/BooksOnWall/BooksOnWall/raw/master/wiki/Ar_scene_type.png)|![State Form edit](https://git.pulsar113.org/BooksOnWall/BooksOnWall/raw/master/wiki/Ar_scene_files.png
)|


-----
[Image and video crop howto](https://git.pulsar113.org/BooksOnWall/BooksOnWall_BackOffice/wiki/Contents%3A+Video+in+AR%3A+options+and+optimization)


