# MongoDB Assignment Workbook Answers

**Dataset:** `db.companies` (collection name: "companies")  
**Commands are written for mongosh.**

---

## 📋 Example Document Structure

```javascript
{
  name: "Google",
  location: "Bangalore",
  cgpa: 8.0,
  skills: ["DSA", "System Design", "OS"],
  benefits: ["WFH", "Gym", "Relocation"],
  salaryBand: { base: 30, bonus: 5, stock: 12 }, // LPA
  interviewRounds: [{ round:1, type:"Online Assessment" }, { round:2, type:"Technical" }],
  headcount: 150000,
  perks: { transport: false }
}
```

---

## Section A. CRUD Basics (40 Questions)

### 1) Insert a new company document for "Tesla" in Bangalore with base = 29 LPA.
```javascript
db.companies.insertOne({
  name: "Tesla",
  location: "Bangalore",
  salaryBand: { base: 29, bonus: 0, stock: 0 }
});
```

### 2) Insert multiple new companies at once (add "Stripe" and "Coinbase").
```javascript
db.companies.insertMany([
  { name: "Stripe", location: "Bangalore", salaryBand: { base: 32, bonus: 4, stock: 15 } },
  { name: "Coinbase", location: "Hyderabad", salaryBand: { base: 31, bonus: 3, stock: 18 } }
]);
```

### 3) Find all companies.
```javascript
db.companies.find({});
```

### 4) Find one company (findOne()) in Bangalore.
```javascript
db.companies.findOne({ location: "Bangalore" });
```

### 5) Find companies offering base > 30 LPA.
```javascript
db.companies.find({ "salaryBand.base": { $gt: 30 } });
```

### 6) Find companies in Hyderabad.
```javascript
db.companies.find({ location: "Hyderabad" });
```

### 7) Find companies requiring CGPA >= 8.0.
```javascript
db.companies.find({ cgpa: { $gte: 8.0 } });
```

### 8) Find companies that list "System Design" in skills.
```javascript
db.companies.find({ skills: "System Design" });
```

### 9) Find companies that offer "Relocation".
```javascript
db.companies.find({ benefits: "Relocation" });
```

### 10) Find companies with stock >= 15 LPA.
```javascript
db.companies.find({ "salaryBand.stock": { $gte: 15 } });
```

### 11) Find companies with at least 4 interview rounds.
```javascript
db.companies.find({ $expr: { $gte: [ { $size: "$interviewRounds" }, 4 ] } });
```

### 12) Find companies with headcount > 5000.
```javascript
db.companies.find({ headcount: { $gt: 5000 } });
```

### 13) Insert a company with only name and location.
```javascript
db.companies.insertOne({ name: "AcmeSoft", location: "Pune" });
```

### 14) Update Amazon's bonus to 6.
```javascript
db.companies.updateOne({ name: "Amazon" }, { $set: { "salaryBand.bonus": 6 } });
```

### 15) Update all companies in Hyderabad to add benefit = "Free Snacks".
```javascript
db.companies.updateMany(
  { location: "Hyderabad" },
  { $addToSet: { benefits: "Free Snacks" } }
);
```

### 16) Add skill "Python" to Google's criteria.
```javascript
db.companies.updateOne({ name: "Google" }, { $addToSet: { skills: "Python" } });
```

### 17) Remove "Gym" from Microsoft benefits.
```javascript
db.companies.updateOne({ name: "Microsoft" }, { $pull: { benefits: "Gym" } });
```

### 18) Replace entire salaryBand for Netflix.
```javascript
db.companies.updateOne(
  { name: "Netflix" },
  { $set: { salaryBand: { base: 35, bonus: 6, stock: 20 } } }
);
```

### 19) Delete company "Infosys".
```javascript
db.companies.deleteOne({ name: "Infosys" });
```

### 20) Delete all companies with base < 10.
```javascript
db.companies.deleteMany({ "salaryBand.base": { $lt: 10 } });
```

### 21) Use $set to add a new field isTopTier: true for Google.
```javascript
db.companies.updateOne({ name: "Google" }, { $set: { isTopTier: true } });
```

### 22) Use $inc to increase Amazon's stock by 2.
```javascript
db.companies.updateOne({ name: "Amazon" }, { $inc: { "salaryBand.stock": 2 } });
```

### 23) Use $rename to rename field headcount → employeeCount.
```javascript
db.companies.updateMany({}, { $rename: { headcount: "employeeCount" } });
```

### 24) Use $unset to remove "bonus" from salaryBand.
```javascript
db.companies.updateMany({}, { $unset: { "salaryBand.bonus": "" } });
```

### 25) Insert 5 dummy companies with minimal fields.
```javascript
db.companies.insertMany([
  { name: "Dummy1" }, { name: "Dummy2" }, { name: "Dummy3" }, { name: "Dummy4" }, { name: "Dummy5" }
]);
```

### 26) Delete all dummy companies.
```javascript
db.companies.deleteMany({ name: { $in: ["Dummy1", "Dummy2", "Dummy3", "Dummy4", "Dummy5"] } });
```

### 27) Find all companies, project only name and salaryBand.
```javascript
db.companies.find({}, { name: 1, salaryBand: 1 });
```

### 28) Find all companies, exclude _id.
```javascript
db.companies.find({}, { _id: 0 });
```

### 29) Find only name and benefits for Microsoft.
```javascript
db.companies.find({ name: "Microsoft" }, { name: 1, benefits: 1, _id: 0 });
```

### 30) Count all companies in Bangalore.
```javascript
db.companies.countDocuments({ location: "Bangalore" });
```

### 31) Count all companies requiring CGPA >= 7.0.
```javascript
db.companies.countDocuments({ cgpa: { $gte: 7.0 } });
```

### 32) Get distinct locations.
```javascript
db.companies.distinct("location");
```

### 33) Get distinct benefits offered.
```javascript
db.companies.distinct("benefits");
```

### 34) Check if any company offers stock = 20.
```javascript
db.companies.findOne({ "salaryBand.stock": 20 }) !== null;
```

### 35) Insert company with nested object { perks: { transport: true } }.
```javascript
db.companies.insertOne({
  name: "ZetaLabs",
  location: "Mumbai",
  perks: { transport: true }
});
```

### 36) Push new round { round: 5, type: "CTO Interview" } to Meta.
```javascript
db.companies.updateOne(
  { name: "Meta" },
  { $push: { interviewRounds: { round: 5, type: "CTO Interview" } } }
);
```

### 37) Pull "HR" round out of Amazon's rounds.
```javascript
db.companies.updateOne(
  { name: "Amazon" },
  { $pull: { interviewRounds: { type: "HR" } } }
);
```

### 38) Add "Health Insurance" only if not present in Swiggy benefits.
```javascript
db.companies.updateOne(
  { name: "Swiggy" },
  { $addToSet: { benefits: "Health Insurance" } }
);
```

### 39) Increase base salary by 2 for all companies in Bangalore.
```javascript
db.companies.updateMany(
  { location: "Bangalore" },
  { $inc: { "salaryBand.base": 2 } }
);
```

### 40) Delete all companies in "Delhi" (if any exist).
```javascript
db.companies.deleteMany({ location: "Delhi" });
```

---

## Section B. Advanced Queries (60 Questions)

### 1) Find companies with base between 25–35.
```javascript
db.companies.find({ "salaryBand.base": { $gte: 25, $lte: 35 } });
```

### 2) Find companies where stock < 10.
```javascript
db.companies.find({ "salaryBand.stock": { $lt: 10 } });
```

### 3) Find companies with bonus > 5 AND stock > 10.
```javascript
// If bonus field may be missing, docs lacking it won't match.
db.companies.find({ "salaryBand.bonus": { $gt: 5 }, "salaryBand.stock": { $gt: 10 } });
```

### 4) Find companies with base >= 30 OR stock >= 12.
```javascript
db.companies.find({ $or: [ { "salaryBand.base": { $gte: 30 } }, { "salaryBand.stock": { $gte: 12 } } ] });
```

### 5) Find companies NOT requiring "OS".
```javascript
db.companies.find({ skills: { $ne: "OS" } });
```

### 6) Find companies requiring at least one skill from ["Java", "C++"].
```javascript
db.companies.find({ skills: { $in: ["Java", "C++"] } });
```

### 7) Find companies requiring BOTH "DSA" and "System Design".
```javascript
db.companies.find({ skills: { $all: ["DSA", "System Design"] } });
```

### 8) Find companies not offering WFH.
```javascript
db.companies.find({ benefits: { $ne: "WFH" } });
```

### 9) Find companies with > 3 benefits.
```javascript
db.companies.find({ $expr: { $gt: [ { $size: "$benefits" }, 3 ] } });
```

### 10) Find companies with exactly 4 interview rounds.
```javascript
db.companies.find({ $expr: { $eq: [ { $size: "$interviewRounds" }, 4 ] } });
```

### 11) Find companies where employeeCount > 2000.
```javascript
db.companies.find({ employeeCount: { $gt: 2000 } });
```

### 12) Find companies offering salaries in multiples of 5 (base % 5 = 0).
```javascript
db.companies.find({ "salaryBand.base": { $mod: [5, 0] } });
```

### 13) Find companies where CGPA is in [6.5, 7.0, 7.5].
```javascript
db.companies.find({ cgpa: { $in: [6.5, 7.0, 7.5] } });
```

### 14) Find companies not in Bangalore.
```javascript
db.companies.find({ location: { $ne: "Bangalore" } });
```

### 15) Use regex to find skills ending in "Design".
```javascript
db.companies.find({ skills: { $regex: /Design$/ } });
```

### 16) Use regex to find companies starting with "A".
```javascript
db.companies.find({ name: { $regex: /^A/ } });
```

### 17) Case-insensitive search for "amazon".
```javascript
db.companies.find({ name: { $regex: /^amazon$/i } });
```

### 18) Find companies where salaryBand.stock exists.
```javascript
db.companies.find({ "salaryBand.stock": { $exists: true } });
```

### 19) Find companies where perks does NOT exist.
```javascript
db.companies.find({ perks: { $exists: false } });
```

### 20) Find companies where salaryBand.base is of type number.
```javascript
db.companies.find({ "salaryBand.base": { $type: "number" } });
```

### 21) Sort companies by base ascending.
```javascript
db.companies.find({}).sort({ "salaryBand.base": 1 });
```

### 22) Sort companies by base descending.
```javascript
db.companies.find({}).sort({ "salaryBand.base": -1 });
```

### 23) Sort by bonus, then stock.
```javascript
db.companies.find({}).sort({ "salaryBand.bonus": 1, "salaryBand.stock": 1 });
```

### 24) Limit results to top 5 highest base salary.
```javascript
db.companies.find({}).sort({ "salaryBand.base": -1 }).limit(5);
```

### 25) Skip first 5 and return next 5.
```javascript
db.companies.find({}).skip(5).limit(5);
```

### 26) Find company with maximum base salary.
```javascript
db.companies.find({}).sort({ "salaryBand.base": -1 }).limit(1);
```

### 27) Find company with minimum CGPA requirement.
```javascript
db.companies.find({ cgpa: { $exists: true } }).sort({ cgpa: 1 }).limit(1);
```

### 28) Return first 3 companies alphabetically by name.
```javascript
db.companies.find({}).sort({ name: 1 }).limit(3);
```

### 29) Find companies with at least one "Technical" interview round.
```javascript
db.companies.find({ "interviewRounds.type": "Technical" });
```

### 30) Find companies where round 2 is "System Design".
```javascript
db.companies.find({ interviewRounds: { $elemMatch: { round: 2, type: "System Design" } } });
```

### 31) Find companies where interviewRounds length > 3.
```javascript
db.companies.find({ $expr: { $gt: [ { $size: "$interviewRounds" }, 3 ] } });
```

### 32) Find companies where second benefit = "WFH".
```javascript
db.companies.find({ "benefits.1": "WFH" });
```

### 33) Use $all to find companies requiring ["DSA", "Java"].
```javascript
db.companies.find({ skills: { $all: ["DSA", "Java"] } });
```

### 34) Use $elemMatch for base > 25 and stock > 5 in salaryBand.
```javascript
// NOTE: This assumes some documents have salaryBand as an ARRAY of objects.
db.companies.find({
  salaryBand: { $elemMatch: { base: { $gt: 25 }, stock: { $gt: 5 } } }
});

// (If salaryBand is an embedded document, use this instead:)
// db.companies.find({ "salaryBand.base": { $gt: 25 }, "salaryBand.stock": { $gt: 5 } });
```

### 35) Use $in for location in ["Hyderabad", "Bangalore"].
```javascript
db.companies.find({ location: { $in: ["Hyderabad", "Bangalore"] } });
```

### 36) Use $nin for location not in ["Mumbai", "Pune"].
```javascript
db.companies.find({ location: { $nin: ["Mumbai", "Pune"] } });
```

### 37) Find company closest to base = 30 (absolute difference).
```javascript
db.companies.aggregate([
  { $addFields: { diff: { $abs: { $subtract: ["$salaryBand.base", 30] } } } },
  { $sort: { diff: 1 } },
  { $limit: 1 },
  { $project: { diff: 0 } }
]);
```

### 38) Use $not to exclude base < 20 (i.e., keep base >= 20).
```javascript
db.companies.find({ "salaryBand.base": { $not: { $lt: 20 } } });
```

### 39) Use $expr to find companies where bonus < base/10.
```javascript
db.companies.find({
  $expr: { $lt: ["$salaryBand.bonus", { $divide: ["$salaryBand.base", 10] }] }
});
```

### 40) Use $size to find companies with exactly 2 benefits.
```javascript
db.companies.find({ benefits: { $size: 2 } });
```

### 41) Project new field totalComp = base+bonus+stock.
```javascript
db.companies.aggregate([
  {
    $project: {
      name: 1,
      totalComp: {
        $add: ["$salaryBand.base", "$salaryBand.bonus", "$salaryBand.stock"]
      }
    }
  }
]);
```

### 42) Find companies where totalComp > 45.
```javascript
db.companies.aggregate([
  {
    $addFields: {
      totalComp: { $add: ["$salaryBand.base", "$salaryBand.bonus", "$salaryBand.stock"] }
    }
  },
  { $match: { totalComp: { $gt: 45 } } }
]);
```

### 43) Sort companies by totalComp descending.
```javascript
db.companies.aggregate([
  { $addFields: { totalComp: { $add: ["$salaryBand.base", "$salaryBand.bonus", "$salaryBand.stock"] } } },
  { $sort: { totalComp: -1 } }
]);
```

### 44) Use $mul to multiply stock by 2.
```javascript
db.companies.updateMany({}, { $mul: { "salaryBand.stock": 2 } });
```

### 45) Use $max to ensure bonus >= 5.
```javascript
db.companies.updateMany({}, { $max: { "salaryBand.bonus": 5 } });
```

### 46) Use $min to cap base salary at 35.
```javascript
db.companies.updateMany({}, { $min: { "salaryBand.base": 35 } });
```

### 47) Use $addToSet to ensure unique benefit "WFH".
```javascript
db.companies.updateMany({}, { $addToSet: { benefits: "WFH" } });
```

### 48) Use arrayFilters to update only 3rd round = "Tech Screen".
```javascript
db.companies.updateMany(
  { "interviewRounds.round": 3 },
  { $set: { "interviewRounds.$[third].type": "Tech Screen" } },
  { arrayFilters: [ { "third.round": 3 } ] }
);
```

### 49) Update multiple docs with $currentDate for lastUpdated.
```javascript
db.companies.updateMany({}, { $currentDate: { lastUpdated: true } });
```

### 50) Delete companies without benefits field.
```javascript
db.companies.deleteMany({ benefits: { $exists: false } });
```

### 51) Upsert: Update "Tesla" if exists, insert if not.
```javascript
db.companies.updateOne(
  { name: "Tesla" },
  {
    $setOnInsert: { location: "Bangalore", salaryBand: { base: 29, bonus: 0, stock: 0 } },
    $set: { lastUpdated: new Date() }
  },
  { upsert: true }
);
```

### 52) Find all companies but exclude "salaryBand".
```javascript
db.companies.find({}, { salaryBand: 0 });
```

### 53) Project only name and computed field doubleStock = stock*2.
```javascript
db.companies.aggregate([
  { $project: { name: 1, doubleStock: { $multiply: ["$salaryBand.stock", 2] } } }
]);
```

### 54) Match companies whose name length = 6 using $expr.
```javascript
db.companies.find({ $expr: { $eq: [ { $strLenCP: "$name" }, 6 ] } });
```

### 55) Query with $mod: base % 2 = 0.
```javascript
db.companies.find({ "salaryBand.base": { $mod: [2, 0] } });
```

### 56) Query with $where: headcount > 2000 (or employeeCount if renamed).
```javascript
db.companies.find({
  $where: function () { return this.employeeCount > 2000 || this.headcount > 2000; }
});
```

### 57) Query using $text after creating text index on skills.
```javascript
db.companies.createIndex({ skills: "text" });
db.companies.find({ $text: { $search: "design" } });
```

### 58) Use collation for case-insensitive sort by name.
```javascript
db.companies.find({}).collation({ locale: "en", strength: 2 }).sort({ name: 1 });
```

### 59) Query with $type: "array" on benefits.
```javascript
db.companies.find({ benefits: { $type: "array" } });
```

### 60) Find companies where "Free Meals" is one of the benefits.
```javascript
db.companies.find({ benefits: "Free Meals" });
```