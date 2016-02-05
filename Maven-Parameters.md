Deploy to VM:

cd into emonocot-portal

mvn package -Pportal.test.vagrant cargo:deploy/redeploy/undeploy

cd into emonocot-harvest

mvn package -Pharvest.test.vagrant cargo:deploy/redeploy/undeploy

