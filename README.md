# 📌 القوائم في Flutter → `ListView.builder`, `GridView.builder`

---

## 🔹 1- تمرير **القائمة نفسها** للـ ListView/GridView

لو عندك بيانات (List أو Model) بتبعتها مباشرةً للـ `builder`.

```dart
class UsersList extends StatelessWidget {
  final List<String> users;

  const UsersList({super.key, required this.users});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: users.length,
      itemBuilder: (context, index) {
        return ListTile(title: Text(users[index]));
      },
    );
  }
}

// الاستخدام
UsersList(users: ["Moustafa", "Ahmed", "Ali"]);
✅ هنا مررت القائمة كاملة كـ parameter.

🔹 2- تمرير العنصر الواحد داخل itemBuilder
داخل itemBuilder تقدر توصل للعنصر مباشرة من القائمة:

dart
نسخ الكود
List<User> users = [
  User(name: "Moustafa", age: 23),
  User(name: "Ahmed", age: 25),
];

ListView.builder(
  itemCount: users.length,
  itemBuilder: (context, index) {
    final user = users[index]; // تمرير العنصر
    return ListTile(
      title: Text(user.name),
      subtitle: Text("Age: ${user.age}"),
    );
  },
);
✅ هنا مررت كل عنصر على حدة للويجت.

🔹 3- تمرير العنصر لصفحة أخرى (Navigation + Parameters)
مثال مع ListView.builder:
dart
نسخ الكود
ListView.builder(
  itemCount: users.length,
  itemBuilder: (context, index) {
    final user = users[index];
    return ListTile(
      title: Text(user.name),
      onTap: () {
        Navigator.push(
          context,
          MaterialPageRoute(
            builder: (_) => DetailsPage(user: user), // تمرير العنصر
          ),
        );
      },
    );
  },
);
الصفحة الثانية:
dart
نسخ الكود
class DetailsPage extends StatelessWidget {
  final User user;
  const DetailsPage({super.key, required this.user});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(user.name)),
      body: Center(child: Text("Age: ${user.age}")),
    );
  }
}
✅ هنا كل عنصر من القائمة يتم تمريره لصفحة التفاصيل عند الضغط عليه.

🔹 4- تمرير بيانات مع GridView.builder
نفس المبدأ، الفرق في طريقة العرض فقط:

dart
نسخ الكود
GridView.builder(
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    childAspectRatio: 3/4,
  ),
  itemCount: products.length,
  itemBuilder: (context, index) {
    final product = products[index];
    return GestureDetector(
      onTap: () {
        Navigator.push(
          context,
          MaterialPageRoute(
            builder: (_) => ProductDetails(product: product),
          ),
        );
      },
      child: Card(
        child: Column(
          children: [
            Image.network(product.imageUrl),
            Text(product.title),
          ],
        ),
      ),
    );
  },
);
✅ هنا مررنا المنتج الواحد للصفحة الثانية.

🔹 5- تمرير البيانات باستخدام Arguments (Named Routes)
لو عايز تبعت البيانات بشكل أعم (مش بس عبر constructor):

dart
نسخ الكود
Navigator.pushNamed(
  context,
  '/details',
  arguments: products[index],
);
وفي صفحة التفاصيل:

dart
نسخ الكود
final product = ModalRoute.of(context)!.settings.arguments as Product;
🎯 ملخص
تمرير القائمة كاملة: كـ parameter للويجت (UsersList(users: list)).

تمرير العنصر الواحد: من خلال itemBuilder (final item = list[index]).

تمرير العنصر لصفحة ثانية: عبر Navigator → DetailsPage(item: item).

تمرير عبر Named Routes: باستخدام arguments و ModalRoute.