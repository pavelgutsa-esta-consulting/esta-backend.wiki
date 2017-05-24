To connect to DB

use esta-backend-contractors

mongo mongodb://esta:esta@ds149511.mlab.com:49511/esta-backend-contractors

to add to db

db.getCollection('contractors').insert({ "name" : "test3", "typeOfWork" : "construction", "location" : [ 50.500231, 30.474544 ] })

To see all

db.getCollection('contractors').find()

To search by radius, radious is specified in mongo in radians, hence 5 miles is divided by 3959 constant

db.getCollection('contractors').find({ location: { $geoWithin: { $centerSphere: [[50.500231, 30.474544], 5 / 3959] } } })