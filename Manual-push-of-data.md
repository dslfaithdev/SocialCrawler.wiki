    #!/bin/bash
    mkdir -p uploaded
    for F in *.json; do 
      echo $F; curl -o status -H 'Content-Type: application/json' -T $F http://crawl.sincere.se/c.php?action=push
      grep "Pushed to db." status && mv -i $F uploaded/
      rm status
    done