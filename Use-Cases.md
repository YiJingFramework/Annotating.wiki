> 为防编码问题，同时照顾对相关内容了解较浅的外国友人（这对我们来说应该大概或许是深入到血液中的 &doge ），除注释外，代码使用了全英语。考虑到用例也会涉及到很多类名和实际概念重名，中文反而更难说清，因此用例以全英文给出（就是懒不想写第二份）。若有难懂之处可以联系添加中文用例。

All the codes could be found in the solution directory `UseCases`.

```csharp
using System.Text.Json;
using YiJingFramework.Annotating;
using YiJingFramework.Annotating.Entities;
using YiJingFramework.PrimitiveTypes;

var store = new AnnotationStore() {
    Title = "Sample Store"
};
store.Tags.Add("QianKun");

var qian = new Gua(Enumerable.Repeat(Yinyang.Yang, 3));
var kun = new Gua(Enumerable.Repeat(Yinyang.Yin, 3));

var namingGroup = store.AddGuaGroup("Naming", "Name");
namingGroup.AddEntry(qian, "QIAN");
namingGroup.AddEntry(kun, "KUN");

var linesGroup = store.AddGuaLinesGroup("Line");
linesGroup.AddEntry(new GuaLines(qian, 0), "Q1");
linesGroup.AddEntry(new GuaLines(qian, 1), "Q2");
linesGroup.AddEntry(new GuaLines(qian, 2), "Q3");
linesGroup.AddEntry(new GuaLines(kun, 0), "K1");
linesGroup.AddEntry(new GuaLines(kun, 1), "K2");
linesGroup.AddEntry(new GuaLines(kun, 2), "K3");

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
//   "gs": [],
//   "gp": [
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
//   ],
//   "gl": [
//     {
//       "t": "Line",
//       "e": [
//         {
//           "t": "111100",
//           "c": "Q1"
//         },
//         {
//           "t": "111010",
//           "c": "Q2"
//         },
//         {
//           "t": "111001",
//           "c": "Q3"
//         },
//         {
//           "t": "000100",
//           "c": "K1"
//         },
//         {
//           "t": "000010",
//           "c": "K2"
//         },
//         {
//           "t": "000001",
//           "c": "K3"
//         }
//       ]
//     }
//   ]
// }
```