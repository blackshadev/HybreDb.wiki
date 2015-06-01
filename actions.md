Creating actions for HybreDb is currently the only way to get information out of the database besides the already available actions. Luckily this is fairly simplistic to do.

Every action has the following prerequisites:
 - It resides within the `HybreDb.Actions` namespace
 - It extends the `IHybreAction` interface and implements its members (`HybreResult Execute(Database db)`)
   - The function `Execute` returns an instance of `HybreResult`, which will be serialized with JSON.net as a return value

