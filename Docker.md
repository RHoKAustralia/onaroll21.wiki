# Docker instructions/reminders
NOTE: this wiki is open so post no **secrets**

run nginx locally (using data from local disk)
> docker run -v \`pwd\`:/data/http -p 8080:80 maxexcloo/nginx-php

run nginx locally (using data from local disk) as background task
> docker run -v \`pwd\`:/data/http -p 8080:80 -d maxexcloo/nginx-php

build data container
> docker run --name onaroll21 onaroll21/onaroll21

run nginx with data from the data container
> docker run --rm -it --volumes-from onaroll21 -p 8080:80 maxexcloo/nginx-php

remove exited containers
> docker rm -v $(docker ps -a -q) 