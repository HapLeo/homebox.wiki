1. 最外层的homebox工程是父工程，必须是普通的maven工程，而不可以是springboot工程。maven工程与springboot工程打包结构不一样，不能通用。
2. 需要在pom.xml中指定jdk的版本、maven编译的java版本以及字符集。
3. 子项目通过在各自的pom.xml中使用<parent>标签来指定父工程，注意**relative**标签的引用正确性。同时，父工程中也要通过<modules>标签标记子工程列表。通常，将父工程的parent指定为springboot-starter-parent。
4. 父工程的<package>标签值设为pom,子工程中springboot工程的<package>标签值设为jar。