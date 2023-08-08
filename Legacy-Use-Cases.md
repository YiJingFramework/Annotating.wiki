> 为防编码问题，同时照顾对相关内容了解较浅的外国友人（这对我们来说应该大概或许是深入到血液中的 &doge ），除注释外，代码使用了全英语。考虑到用例也会涉及到很多类名和实际概念重名，中文反而更难说清，因此用例以全英文给出（就是懒不想写第二份）。若有难懂之处可以联系添加中文用例。

All the codes could be found in the solution directory `UseCases`.

```csharp
using System.Text.Json;
using YiJingFramework.Annotating;
using YiJingFramework.PrimitiveTypes;

var store = new AnnotationStore() {
    Title = "Sample Store"
};
store.Tags.Add("QianKun");

var qian = new Gua(Enumerable.Repeat(Yinyang.Yang, 3));
var kun = new Gua(Enumerable.Repeat(Yinyang.Yin, 3));

var namingGroup = store.AddGroup("Naming", "Name");
namingGroup.AddEntry(qian.ToString(), "QIAN");
namingGroup.AddEntry(kun.ToString(), "KUN");

Console.WriteLine(store.SerializeToJsonString(new JsonSerializerOptions {
    WriteIndented = true
}));
Console.WriteLine();
// Output:
// {
//   "n": "Sample Store",
//   "t": [
//     "QianKun"
//   ],
//   "g": [
//     {
//       "t": "Naming",
//       "e": [
//         {
//           "t": "111",
//           "c": "QIAN"
//         },
//         {
//           "t": "000",
//           "c": "KUN"
//         }
//       ],
//       "c": "Name"
//     }
//   ]
// }
```