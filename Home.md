# Welcome to the ojug-shirotalk wiki!

### Steps to make the application run:

1. Checkout the codebase.
2. Run hsqldb (run start-hsqldb.sh*, or if on GGTS, right-click->Run As->hsqldb on hsqldb.launch)
3. Uncomment the hibernate.hbm2ddl.auto property in persistence.xml  
`<!-- <property name="hibernate.hbm2ddl.auto" value="create" /> -->`  
4. Seed the database by running SeedData.groovy as a JUnit Test.
5. Comment or remove the hibernate.hbm2ddl.auto property in persisentce.xml
6. Create War using "gradle war"
7. Deploy war file to a Servlet Container

*This script can be changed to start-hsqldb.bat if working on Windows machines.


