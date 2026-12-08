# كود Voxa Party (نسخة محلية)

كل ملف تحت عنوانه. انسخ المحتوى في ملف بنفس المسار.

## `pubspec.yaml`

````
name: voxa_party
description: Voxa Party - تطبيق غرف صوتية يعمل محليًا بالكامل (بدون خادم ولا قاعدة بيانات).
publish_to: "none"
version: 1.0.0+1

environment:
  sdk: ">=3.3.0 <4.0.0"

dependencies:
  flutter:
    sdk: flutter
  flutter_svg: ^2.0.10
  lottie: ^3.1.2
  shared_preferences: ^2.2.3

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^4.0.0
  flutter_launcher_icons: ^0.13.1

flutter_launcher_icons:
  android: true
  ios: false
  image_path: "assets/icons/app-icon.png"

flutter:
  uses-material-design: true
  assets:
    - assets/images/
    - assets/images/gift_icon/
    - assets/images/room_categories/
    - assets/images/room_covers/
    - assets/images/room_leaderboard/
    - assets/icons/
    - assets/icons/livestream/
    - assets/animations/
````

## `.gitignore`

````
.dart_tool/
build/
.flutter-plugins
.flutter-plugins-dependencies
.packages
pubspec.lock
android/
ios/
*.iml
.idea/
````

## `.github/workflows/build-apk.yml`

````
name: Build APK
on:
  workflow_dispatch:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - name: Generate Android scaffolding
        run: flutter create . --platforms=android --org com.voxa --project-name voxa_party
      - run: flutter pub get
      - run: dart run flutter_launcher_icons
      - run: flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: VoxaParty-apk
          path: build/app/outputs/flutter-apk/app-release.apk
````

## `README.md`

````
# Voxa Party (نسخة محلية)

تطبيق Flutter بنفس شكل وأصول VoxaParty، **بيشتغل بالكامل على الجهاز**:
بدون خادم، بدون قاعدة بيانات، وبدون إنترنت. البيانات (الرصيد، الغرف، الملف الشخصي) بتتحفظ محليًا بـ shared_preferences.

## الموجود
- الرئيسية: بانرات، تصنيفات، بحث، غرف
- غرفة صوتية (محاكاة محلية): 8 مقاعد، مايك، شات، هدايا بحركة
- إنشاء غرفة، لوحة المتصدرين، المكافأة اليومية، متجر العملات (تجريبي)
- المستوى و VIP، تحويل الألماس، تعديل الملف، الإعدادات

## مهم
الصوت الحقيقي بين أكتر من جهاز محتاج خدمة بث (زي ZEGO) وخادم. هنا المايك واللاعبين الآخرين **محاكاة**.

## البناء من الموبايل (GitHub Actions)
1. ارفع محتوى المجلد ده على repo في GitHub (فرع `main`).
2. من تبويب Actions شغّل **Build APK**.
3. نزّل ملف `VoxaParty-apk` من الـ Artifacts.

## البناء من كمبيوتر
```
flutter create . --platforms=android --org com.voxa --project-name voxa_party
flutter pub get
dart run flutter_launcher_icons
flutter build apk --release
```
````

## `lib/main.dart`

````
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';
import 'store.dart';
import 'theme.dart';
import 'home.dart';
import 'me.dart';
import 'create_room.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final store = AppStore();
  await store.load();
  runApp(VoxaApp(store: store));
}

class VoxaApp extends StatelessWidget {
  final AppStore store;
  const VoxaApp({super.key, required this.store});

  @override
  Widget build(BuildContext context) {
    return StoreScope(
      store: store,
      child: MaterialApp(
        title: 'Voxa Party',
        debugShowCheckedModeBanner: false,
        theme: buildTheme(),
        builder: (context, child) =>
            Directionality(textDirection: TextDirection.rtl, child: child!),
        home: const Shell(),
      ),
    );
  }
}

class Shell extends StatefulWidget {
  const Shell({super.key});
  @override
  State<Shell> createState() => _ShellState();
}

class _ShellState extends State<Shell> {
  int _i = 0;

  Widget _navIcon(String path, bool active) => SvgPicture.asset(
        path,
        width: 24,
        height: 24,
        colorFilter: ColorFilter.mode(active ? kAccent : kTextDim, BlendMode.srcIn),
      );

  @override
  Widget build(BuildContext context) {
    final pages = const [HomePage(), LeaderboardPage(), MePage()];
    final idx = _i > 1 ? _i - 1 : _i; // الزر الأوسط (إنشاء غرفة) ليس صفحة
    return Scaffold(
      body: IndexedStack(index: idx, children: pages),
      bottomNavigationBar: NavigationBar(
        backgroundColor: kCard,
        indicatorColor: kAccent.withOpacity(0.2),
        selectedIndex: _i,
        onDestinationSelected: (v) {
          if (v == 1) {
            Navigator.push(context,
                MaterialPageRoute(builder: (_) => const CreateRoomPage()));
            return;
          }
          setState(() => _i = v);
        },
        destinations: [
          NavigationDestination(
              icon: _navIcon('assets/icons/home.svg', false),
              selectedIcon: _navIcon('assets/icons/home.svg', true),
              label: 'الرئيسية'),
          NavigationDestination(
              icon: const Icon(Icons.add_circle_outline, color: kTextDim),
              label: 'غرفة جديدة'),
          NavigationDestination(
              icon: _navIcon('assets/icons/trophy-icon.svg', false),
              selectedIcon: _navIcon('assets/icons/trophy-icon.svg', true),
              label: 'الترتيب'),
          NavigationDestination(
              icon: _navIcon('assets/icons/profile-icon.svg', false),
              selectedIcon: _navIcon('assets/icons/profile-icon.svg', true),
              label: 'حسابي'),
        ],
      ),
    );
  }
}
````

## `lib/theme.dart`

````
import 'package:flutter/material.dart';

const kBg = Color(0xFF120A24);
const kCard = Color(0xFF1E1237);
const kAccent = Color(0xFFB66BFF);
const kGold = Color(0xFFFFC857);
const kTextDim = Color(0xFFB8A9D6);

ThemeData buildTheme() {
  return ThemeData(
    useMaterial3: true,
    brightness: Brightness.dark,
    scaffoldBackgroundColor: kBg,
    colorScheme: const ColorScheme.dark(
      primary: kAccent,
      secondary: kGold,
      surface: kCard,
    ),
    appBarTheme: const AppBarTheme(
      backgroundColor: kBg,
      elevation: 0,
      centerTitle: true,
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: kCard,
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(14),
        borderSide: BorderSide.none,
      ),
    ),
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        backgroundColor: kAccent,
        foregroundColor: Colors.white,
        minimumSize: const Size.fromHeight(48),
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(14)),
      ),
    ),
  );
}

void toast(BuildContext context, String msg) {
  ScaffoldMessenger.of(context)
    ..hideCurrentSnackBar()
    ..showSnackBar(SnackBar(content: Text(msg), duration: const Duration(seconds: 2)));
}

Widget coinChip(int v) => Container(
      padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 5),
      decoration: BoxDecoration(color: kCard, borderRadius: BorderRadius.circular(20)),
      child: Row(mainAxisSize: MainAxisSize.min, children: [
        Image.asset('assets/icons/v_coin.png', width: 18, height: 18),
        const SizedBox(width: 6),
        Text('$v', style: const TextStyle(fontWeight: FontWeight.bold, color: kGold)),
      ]),
    );
````

## `lib/store.dart`

````
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class Room {
  final String id;
  final String name;
  final String category;
  final int cover;
  final String host;
  final int listeners;
  final bool mine;
  const Room({
    required this.id,
    required this.name,
    required this.category,
    required this.cover,
    required this.host,
    required this.listeners,
    this.mine = false,
  });

  Map<String, dynamic> toJson() => {
        'id': id,
        'name': name,
        'category': category,
        'cover': cover,
        'host': host,
        'listeners': listeners,
      };

  static Room fromJson(Map<String, dynamic> j) => Room(
        id: j['id'] as String,
        name: j['name'] as String,
        category: j['category'] as String,
        cover: (j['cover'] as num).toInt(),
        host: j['host'] as String,
        listeners: (j['listeners'] as num).toInt(),
        mine: true,
      );
}

class Gift {
  final String name;
  final String icon;
  final int price;
  const Gift(this.name, this.icon, this.price);
}

const kGifts = <Gift>[
  Gift('وردة', 'assets/images/gift_icon/mawar.png', 10),
  Gift('عملات', 'assets/images/gift_icon/shooting_coins.png', 100),
  Gift('رشّ فلوس', 'assets/images/gift_icon/tembakan_uang.png', 500),
  Gift('حظ سعيد', 'assets/images/gift_icon/keberuntungan_cover.png', 1000),
  Gift('صندوق', 'assets/icons/gift-chessbox.png', 2000),
];

const kCategories = <List<String>>[
  ['الكل', ''],
  ['بارتي', 'party'],
  ['كاريوكي', 'karaoke'],
  ['دردشة', 'talk'],
  ['ألعاب', 'gaming'],
  ['موسيقى', 'music'],
];

const _seedRooms = <Room>[
  Room(id: 's1', name: 'سهرة الليل', category: 'party', cover: 1, host: 'ليلى', listeners: 128),
  Room(id: 's2', name: 'كاريوكي الأصدقاء', category: 'karaoke', cover: 2, host: 'سامي', listeners: 84),
  Room(id: 's3', name: 'قعدة رايقة', category: 'talk', cover: 3, host: 'نور', listeners: 52),
  Room(id: 's4', name: 'تحدي الألعاب', category: 'gaming', cover: 1, host: 'كريم', listeners: 210),
  Room(id: 's5', name: 'أغاني وطرب', category: 'music', cover: 2, host: 'منى', listeners: 97),
  Room(id: 's6', name: 'ونسة الصحاب', category: 'talk', cover: 3, host: 'هدى', listeners: 33),
];

class AppStore extends ChangeNotifier {
  late SharedPreferences _p;

  String name = 'ضيف';
  String bio = '';
  int coins = 1000;
  int diamonds = 0;
  int xp = 0;
  int vip = 0;
  int sentTotal = 0;
  int streak = 0;
  String lastReward = '';
  bool sound = true;
  List<Room> myRooms = [];

  List<Room> get rooms => [...myRooms, ..._seedRooms];
  int get level => xp ~/ 500 + 1;
  double get levelProgress => (xp % 500) / 500.0;

  Future<void> load() async {
    _p = await SharedPreferences.getInstance();
    name = _p.getString('name') ?? name;
    bio = _p.getString('bio') ?? bio;
    coins = _p.getInt('coins') ?? coins;
    diamonds = _p.getInt('diamonds') ?? diamonds;
    xp = _p.getInt('xp') ?? xp;
    vip = _p.getInt('vip') ?? vip;
    sentTotal = _p.getInt('sentTotal') ?? sentTotal;
    streak = _p.getInt('streak') ?? streak;
    lastReward = _p.getString('lastReward') ?? lastReward;
    sound = _p.getBool('sound') ?? sound;
    final raw = _p.getString('myRooms');
    if (raw != null) {
      try {
        final list = (jsonDecode(raw) as List).cast<Map<String, dynamic>>();
        myRooms = list.map(Room.fromJson).toList();
      } catch (_) {
        myRooms = [];
      }
    }
  }

  Future<void> _save() async {
    await _p.setString('name', name);
    await _p.setString('bio', bio);
    await _p.setInt('coins', coins);
    await _p.setInt('diamonds', diamonds);
    await _p.setInt('xp', xp);
    await _p.setInt('vip', vip);
    await _p.setInt('sentTotal', sentTotal);
    await _p.setInt('streak', streak);
    await _p.setString('lastReward', lastReward);
    await _p.setBool('sound', sound);
    await _p.setString('myRooms', jsonEncode(myRooms.map((r) => r.toJson()).toList()));
  }

  void _changed() {
    notifyListeners();
    _save();
  }

  void updateProfile(String n, String b) {
    final t = n.trim();
    if (t.isNotEmpty) name = t;
    bio = b.trim();
    _changed();
  }

  void setSound(bool v) {
    sound = v;
    _changed();
  }

  void addXp(int v) {
    xp += v;
    _changed();
  }

  /// يرجع true لو اتبعتت الهدية.
  bool sendGift(Gift g) {
    if (coins < g.price) return false;
    coins -= g.price;
    sentTotal += g.price;
    xp += g.price ~/ 2 + 1;
    _changed();
    return true;
  }

  void addCoins(int v) {
    coins += v;
    _changed();
  }

  void addDiamonds(int v) {
    diamonds += v;
    _changed();
  }

  /// تحويل الألماس لعملات (10 ألماس = 8 عملات).
  bool exchangeDiamonds(int d) {
    if (d <= 0 || diamonds < d) return false;
    diamonds -= d;
    coins += (d * 8) ~/ 10;
    _changed();
    return true;
  }

  String _today() {
    final n = DateTime.now();
    return '${n.year}-${n.month}-${n.day}';
  }

  bool get canClaimDaily => lastReward != _today();

  int claimDaily() {
    if (!canClaimDaily) return 0;
    final y = DateTime.now().subtract(const Duration(days: 1));
    final yStr = '${y.year}-${y.month}-${y.day}';
    streak = (lastReward == yStr) ? streak + 1 : 1;
    final reward = 100 + (streak.clamp(1, 7) - 1) * 25;
    coins += reward;
    lastReward = _today();
    _changed();
    return reward;
  }

  bool buyVip(int tier, int price) {
    if (vip >= tier || coins < price) return false;
    coins -= price;
    vip = tier;
    _changed();
    return true;
  }

  Room createRoom(String roomName, String category) {
    final r = Room(
      id: 'm${DateTime.now().millisecondsSinceEpoch}',
      name: roomName.trim().isEmpty ? 'غرفة $name' : roomName.trim(),
      category: category.isEmpty ? 'talk' : category,
      cover: (myRooms.length % 3) + 1,
      host: name,
      listeners: 1,
      mine: true,
    );
    myRooms = [r, ...myRooms];
    _changed();
    return r;
  }

  void deleteRoom(String id) {
    myRooms = myRooms.where((r) => r.id != id).toList();
    _changed();
  }

  Future<void> resetAll() async {
    await _p.clear();
    name = 'ضيف';
    bio = '';
    coins = 1000;
    diamonds = 0;
    xp = 0;
    vip = 0;
    sentTotal = 0;
    streak = 0;
    lastReward = '';
    sound = true;
    myRooms = [];
    notifyListeners();
  }
}

class StoreScope extends InheritedNotifier<AppStore> {
  const StoreScope({super.key, required AppStore store, required super.child})
      : super(notifier: store);

  static AppStore of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<StoreScope>()!.notifier!;
}
````

## `lib/home.dart`

````
import 'dart:async';
import 'package:flutter/material.dart';
import 'store.dart';
import 'theme.dart';
import 'room.dart';

class HomePage extends StatefulWidget {
  const HomePage({super.key});
  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  final _pc = PageController();
  Timer? _t;
  int _banner = 0;
  String _cat = '';
  String _q = '';

  @override
  void initState() {
    super.initState();
    _t = Timer.periodic(const Duration(seconds: 4), (_) {
      if (!_pc.hasClients) return;
      _banner = (_banner + 1) % 2;
      _pc.animateToPage(_banner,
          duration: const Duration(milliseconds: 400), curve: Curves.easeOut);
    });
  }

  @override
  void dispose() {
    _t?.cancel();
    _pc.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    final rooms = s.rooms.where((r) {
      final okCat = _cat.isEmpty || r.category == _cat;
      final okQ = _q.isEmpty || r.name.contains(_q) || r.host.contains(_q);
      return okCat && okQ;
    }).toList();

    return SafeArea(
      child: CustomScrollView(
        slivers: [
          SliverToBoxAdapter(
            child: Padding(
              padding: const EdgeInsets.fromLTRB(16, 12, 16, 8),
              child: Row(children: [
                Image.asset('assets/images/app-logo-with-text-small.png', height: 36),
                const Spacer(),
                coinChip(s.coins),
              ]),
            ),
          ),
          SliverToBoxAdapter(
            child: Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16),
              child: TextField(
                onChanged: (v) => setState(() => _q = v.trim()),
                decoration: const InputDecoration(
                  hintText: 'ابحث عن غرفة أو مضيف',
                  prefixIcon: Icon(Icons.search),
                ),
              ),
            ),
          ),
          SliverToBoxAdapter(
            child: Padding(
              padding: const EdgeInsets.all(16),
              child: SizedBox(
                height: 140,
                child: PageView(
                  controller: _pc,
                  onPageChanged: (i) => _banner = i,
                  children: [
                    for (final b in ['banner1', 'banner2'])
                      ClipRRect(
                        borderRadius: BorderRadius.circular(18),
                        child: Image.asset('assets/images/$b.png', fit: BoxFit.cover),
                      ),
                  ],
                ),
              ),
            ),
          ),
          SliverToBoxAdapter(
            child: SizedBox(
              height: 44,
              child: ListView.separated(
                scrollDirection: Axis.horizontal,
                padding: const EdgeInsets.symmetric(horizontal: 16),
                itemCount: kCategories.length,
                separatorBuilder: (_, __) => const SizedBox(width: 8),
                itemBuilder: (_, i) {
                  final c = kCategories[i];
                  final sel = _cat == c[1];
                  return ChoiceChip(
                    label: Text(c[0]),
                    selected: sel,
                    selectedColor: kAccent,
                    onSelected: (_) => setState(() => _cat = c[1]),
                  );
                },
              ),
            ),
          ),
          if (rooms.isEmpty)
            const SliverFillRemaining(
              hasScrollBody: false,
              child: Center(child: Text('مفيش غرف مطابقة', style: TextStyle(color: kTextDim))),
            )
          else
            SliverPadding(
              padding: const EdgeInsets.all(16),
              sliver: SliverGrid(
                gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                  crossAxisCount: 2,
                  mainAxisSpacing: 12,
                  crossAxisSpacing: 12,
                  childAspectRatio: 0.85,
                ),
                delegate: SliverChildBuilderDelegate(
                  (_, i) => RoomCard(room: rooms[i]),
                  childCount: rooms.length,
                ),
              ),
            ),
        ],
      ),
    );
  }
}

class RoomCard extends StatelessWidget {
  final Room room;
  const RoomCard({super.key, required this.room});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () => Navigator.push(
          context, MaterialPageRoute(builder: (_) => RoomPage(room: room))),
      child: ClipRRect(
        borderRadius: BorderRadius.circular(18),
        child: Stack(fit: StackFit.expand, children: [
          Image.asset('assets/images/room_covers/room_cover_${room.cover}.jpg',
              fit: BoxFit.cover),
          Container(
            decoration: const BoxDecoration(
              gradient: LinearGradient(
                begin: Alignment.topCenter,
                end: Alignment.bottomCenter,
                colors: [Colors.transparent, Colors.black87],
              ),
            ),
          ),
          Positioned(
            top: 8,
            right: 8,
            child: Container(
              padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 3),
              decoration: BoxDecoration(
                  color: Colors.black54, borderRadius: BorderRadius.circular(12)),
              child: Row(mainAxisSize: MainAxisSize.min, children: [
                const Icon(Icons.headphones, size: 14, color: kGold),
                const SizedBox(width: 4),
                Text('${room.listeners}', style: const TextStyle(fontSize: 12)),
              ]),
            ),
          ),
          Positioned(
            left: 10,
            right: 10,
            bottom: 10,
            child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
              Text(room.name,
                  maxLines: 1,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 15)),
              const SizedBox(height: 2),
              Text('المضيف: ${room.host}',
                  style: const TextStyle(color: kTextDim, fontSize: 12)),
            ]),
          ),
        ]),
      ),
    );
  }
}
````

## `lib/create_room.dart`

````
import 'package:flutter/material.dart';
import 'store.dart';
import 'theme.dart';
import 'room.dart';

class CreateRoomPage extends StatefulWidget {
  const CreateRoomPage({super.key});
  @override
  State<CreateRoomPage> createState() => _CreateRoomPageState();
}

class _CreateRoomPageState extends State<CreateRoomPage> {
  final _name = TextEditingController();
  String _cat = 'talk';

  @override
  void dispose() {
    _name.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    return Scaffold(
      appBar: AppBar(title: const Text('إنشاء غرفة')),
      body: ListView(padding: const EdgeInsets.all(16), children: [
        TextField(
          controller: _name,
          maxLength: 30,
          decoration: const InputDecoration(hintText: 'اسم الغرفة'),
        ),
        const SizedBox(height: 8),
        const Text('النوع', style: TextStyle(color: kTextDim)),
        const SizedBox(height: 8),
        Wrap(spacing: 8, runSpacing: 8, children: [
          for (final c in kCategories.skip(1))
            ChoiceChip(
              label: Text(c[0]),
              selected: _cat == c[1],
              selectedColor: kAccent,
              onSelected: (_) => setState(() => _cat = c[1]),
            ),
        ]),
        const SizedBox(height: 24),
        ElevatedButton(
          onPressed: () {
            final r = s.createRoom(_name.text, _cat);
            Navigator.pushReplacement(
                context, MaterialPageRoute(builder: (_) => RoomPage(room: r)));
          },
          child: const Text('ابدأ الغرفة'),
        ),
      ]),
    );
  }
}
````

## `lib/room.dart`

````
import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';
import 'store.dart';
import 'theme.dart';

class _Msg {
  final String user;
  final String text;
  final bool system;
  const _Msg(this.user, this.text, {this.system = false});
}

class _Seat {
  String? user;
  bool muted;
  bool bot;
  _Seat({this.user, this.muted = false, this.bot = false});
}

const _botNames = ['ليلى', 'سامي', 'نور', 'كريم', 'منى', 'هدى', 'يوسف', 'سارة'];
const _botTexts = [
  'مساء الخير على الجميع',
  'الغرفة حلوة النهاردة',
  'مين يسمعنا أغنية؟',
  'ههههه',
  'أهلاً بالجديد',
  'صوتك واضح',
  'يلا نبدأ التحدي',
  'تسلم يا مضيف',
];

class RoomPage extends StatefulWidget {
  final Room room;
  const RoomPage({super.key, required this.room});
  @override
  State<RoomPage> createState() => _RoomPageState();
}

class _RoomPageState extends State<RoomPage> {
  final _rand = Random();
  final _input = TextEditingController();
  final _scroll = ScrollController();
  final List<_Msg> _msgs = [];
  late final List<_Seat> _seats;
  Timer? _timer;
  int _mySeat = -1;
  String? _flyIcon;
  int _flyKey = 0;

  @override
  void initState() {
    super.initState();
    _seats = List.generate(8, (_) => _Seat());
    _seats[0] = _Seat(user: widget.room.host, bot: true);
    final extra = widget.room.mine ? 0 : 3;
    for (var i = 0; i < extra; i++) {
      _seats[i + 1] = _Seat(
          user: _botNames[_rand.nextInt(_botNames.length)],
          bot: true,
          muted: _rand.nextBool());
    }
    _msgs.add(_Msg('', 'أهلاً بك في ${widget.room.name}', system: true));
    _timer = Timer.periodic(const Duration(seconds: 7), (_) {
      if (!mounted || widget.room.mine) return;
      _add(_Msg(_botNames[_rand.nextInt(_botNames.length)],
          _botTexts[_rand.nextInt(_botTexts.length)]));
    });
    WidgetsBinding.instance.addPostFrameCallback((_) {
      final s = StoreScope.of(context);
      s.addXp(5);
    });
  }

  @override
  void dispose() {
    _timer?.cancel();
    _input.dispose();
    _scroll.dispose();
    super.dispose();
  }

  void _add(_Msg m) {
    if (!mounted) return;
    setState(() => _msgs.add(m));
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (_scroll.hasClients) {
        _scroll.animateTo(_scroll.position.maxScrollExtent + 80,
            duration: const Duration(milliseconds: 200), curve: Curves.easeOut);
      }
    });
  }

  void _tapSeat(int i) {
    final s = StoreScope.of(context);
    final seat = _seats[i];
    setState(() {
      if (seat.user == null) {
        if (_mySeat >= 0) _seats[_mySeat] = _Seat();
        _seats[i] = _Seat(user: s.name);
        _mySeat = i;
      } else if (i == _mySeat) {
        _seats[i] = _Seat();
        _mySeat = -1;
      }
    });
  }

  void _toggleMic() {
    if (_mySeat < 0) {
      toast(context, 'اقعد على مقعد الأول');
      return;
    }
    setState(() => _seats[_mySeat].muted = !_seats[_mySeat].muted);
  }

  void _send() {
    final t = _input.text.trim();
    if (t.isEmpty) return;
    _input.clear();
    _add(_Msg(StoreScope.of(context).name, t));
  }

  void _openGifts() {
    final s = StoreScope.of(context);
    showModalBottomSheet(
      context: context,
      backgroundColor: kCard,
      shape: const RoundedRectangleBorder(
          borderRadius: BorderRadius.vertical(top: Radius.circular(20))),
      builder: (ctx) => StatefulBuilder(builder: (ctx, setSheet) {
        return Directionality(
          textDirection: TextDirection.rtl,
          child: Padding(
            padding: const EdgeInsets.all(16),
            child: Column(mainAxisSize: MainAxisSize.min, children: [
              Row(children: [
                const Text('الهدايا',
                    style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
                const Spacer(),
                coinChip(s.coins),
              ]),
              const SizedBox(height: 12),
              GridView.count(
                shrinkWrap: true,
                crossAxisCount: 3,
                mainAxisSpacing: 10,
                crossAxisSpacing: 10,
                childAspectRatio: 0.9,
                physics: const NeverScrollableScrollPhysics(),
                children: [
                  for (final g in kGifts)
                    InkWell(
                      borderRadius: BorderRadius.circular(14),
                      onTap: () {
                        if (!s.sendGift(g)) {
                          toast(ctx, 'رصيدك مش كفاية، اشحن من المتجر');
                          return;
                        }
                        setSheet(() {});
                        Navigator.pop(ctx);
                        setState(() {
                          _flyIcon = g.icon;
                          _flyKey++;
                        });
                        _add(_Msg('', '${s.name} أرسل ${g.name}', system: true));
                      },
                      child: Container(
                        decoration: BoxDecoration(
                          color: kBg,
                          borderRadius: BorderRadius.circular(14),
                        ),
                        child: Column(
                            mainAxisAlignment: MainAxisAlignment.center,
                            children: [
                              Image.asset(g.icon, width: 52, height: 52),
                              const SizedBox(height: 6),
                              Text(g.name, style: const TextStyle(fontSize: 12)),
                              Row(mainAxisSize: MainAxisSize.min, children: [
                                Image.asset('assets/icons/v_coin.png',
                                    width: 12, height: 12),
                                const SizedBox(width: 3),
                                Text('${g.price}',
                                    style: const TextStyle(
                                        fontSize: 12, color: kGold)),
                              ]),
                            ]),
                      ),
                    ),
                ],
              ),
            ]),
          ),
        );
      }),
    );
  }

  Widget _seatWidget(int i) {
    final seat = _seats[i];
    final mine = i == _mySeat;
    final empty = seat.user == null;
    final img = empty
        ? 'assets/icons/seat-open-flat.png'
        : (seat.muted ? 'assets/icons/seat-muted.png' : 'assets/icons/seat-basic.png');
    return GestureDetector(
      onTap: () => _tapSeat(i),
      child: Column(children: [
        Stack(alignment: Alignment.center, children: [
          if (!empty && !seat.muted)
            SizedBox(
              width: 72,
              height: 72,
              child: Lottie.asset('assets/animations/circle-beam.json',
                  errorBuilder: (_, __, ___) => const SizedBox()),
            ),
          Container(
            width: 56,
            height: 56,
            decoration: BoxDecoration(
              shape: BoxShape.circle,
              border: mine ? Border.all(color: kGold, width: 2) : null,
            ),
            child: ClipOval(child: Image.asset(img, fit: BoxFit.cover)),
          ),
        ]),
        const SizedBox(height: 4),
        Text(empty ? '${i + 1}' : seat.user!,
            maxLines: 1,
            overflow: TextOverflow.ellipsis,
            style: TextStyle(
                fontSize: 11, color: mine ? kGold : kTextDim)),
      ]),
    );
  }

  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    final iSit = _mySeat >= 0;
    final muted = iSit && _seats[_mySeat].muted;
    return Scaffold(
      body: Stack(children: [
        Positioned.fill(
          child: Image.asset('assets/images/room_bg_1.png', fit: BoxFit.cover),
        ),
        Positioned.fill(child: Container(color: Colors.black54)),
        SafeArea(
          child: Column(children: [
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
              child: Row(children: [
                IconButton(
                    onPressed: () => Navigator.pop(context),
                    icon: const Icon(Icons.keyboard_arrow_down)),
                Expanded(
                  child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text(widget.room.name,
                            style: const TextStyle(
                                fontWeight: FontWeight.bold, fontSize: 16)),
                        Text('المضيف: ${widget.room.host}',
                            style: const TextStyle(fontSize: 12, color: kTextDim)),
                      ]),
                ),
                coinChip(s.coins),
              ]),
            ),
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
              child: GridView.count(
                shrinkWrap: true,
                physics: const NeverScrollableScrollPhysics(),
                crossAxisCount: 4,
                mainAxisSpacing: 12,
                childAspectRatio: 0.85,
                children: [for (var i = 0; i < 8; i++) _seatWidget(i)],
              ),
            ),
            Expanded(
              child: ListView.builder(
                controller: _scroll,
                padding: const EdgeInsets.symmetric(horizontal: 12),
                itemCount: _msgs.length,
                itemBuilder: (_, i) {
                  final m = _msgs[i];
                  return Padding(
                    padding: const EdgeInsets.symmetric(vertical: 3),
                    child: m.system
                        ? Text(m.text,
                            style: const TextStyle(color: kGold, fontSize: 13))
                        : RichText(
                            text: TextSpan(children: [
                              TextSpan(
                                  text: '${m.user}: ',
                                  style: const TextStyle(
                                      color: kAccent,
                                      fontWeight: FontWeight.bold)),
                              TextSpan(
                                  text: m.text,
                                  style: const TextStyle(color: Colors.white)),
                            ]),
                          ),
                  );
                },
              ),
            ),
            Padding(
              padding: const EdgeInsets.fromLTRB(8, 4, 8, 8),
              child: Row(children: [
                IconButton(
                  onPressed: _toggleMic,
                  icon: Icon(
                      !iSit
                          ? Icons.mic_none
                          : (muted ? Icons.mic_off : Icons.mic),
                      color: iSit && !muted ? kAccent : kTextDim),
                ),
                Expanded(
                  child: TextField(
                    controller: _input,
                    onSubmitted: (_) => _send(),
                    decoration: const InputDecoration(
                        hintText: 'اكتب رسالة...',
                        contentPadding:
                            EdgeInsets.symmetric(horizontal: 14, vertical: 10)),
                  ),
                ),
                IconButton(onPressed: _send, icon: const Icon(Icons.send)),
                IconButton(
                  onPressed: _openGifts,
                  icon: Image.asset('assets/icons/gift_icon.png',
                      width: 28, height: 28),
                ),
              ]),
            ),
          ]),
        ),
        if (_flyIcon != null)
          Positioned.fill(
            child: IgnorePointer(
              child: TweenAnimationBuilder<double>(
                key: ValueKey(_flyKey),
                tween: Tween(begin: 0, end: 1),
                duration: const Duration(milliseconds: 1400),
                onEnd: () => setState(() => _flyIcon = null),
                builder: (_, t, __) => Opacity(
                  opacity: (1 - t).clamp(0.0, 1.0),
                  child: Transform.translate(
                    offset: Offset(0, 80 - 220 * t),
                    child: Transform.scale(
                      scale: 1 + t,
                      child: Center(
                          child: Image.asset(_flyIcon!, width: 110, height: 110)),
                    ),
                  ),
                ),
              ),
            ),
          ),
      ]),
    );
  }
}
````

## `lib/me.dart`

````
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';
import 'store.dart';
import 'theme.dart';

Widget _avatar(String name, {double size = 64}) => Container(
      width: size,
      height: size,
      alignment: Alignment.center,
      decoration: const BoxDecoration(
        shape: BoxShape.circle,
        gradient: LinearGradient(colors: [kAccent, Color(0xFF6B8CFF)]),
      ),
      child: Text(name.isEmpty ? '?' : String.fromCharCode(name.runes.first),
          style: TextStyle(fontSize: size * 0.45, fontWeight: FontWeight.bold)),
    );

// ───────────────────────── لوحة الترتيب ─────────────────────────
class LeaderboardPage extends StatelessWidget {
  const LeaderboardPage({super.key});

  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    final rows = <MapEntry<String, int>>[
      const MapEntry('ليلى', 52000),
      const MapEntry('سامي', 38500),
      const MapEntry('نور', 21000),
      const MapEntry('كريم', 12400),
      const MapEntry('منى', 8200),
      MapEntry(s.name, s.sentTotal),
    ]..sort((a, b) => b.value.compareTo(a.value));

    return Stack(children: [
      Positioned.fill(
        child: Image.asset('assets/images/room_leaderboard/background.jpg',
            fit: BoxFit.cover),
      ),
      Positioned.fill(child: Container(color: Colors.black54)),
      SafeArea(
        child: Column(children: [
          const Padding(
            padding: EdgeInsets.all(16),
            child: Text('لوحة المتصدرين (أكثر إرسالًا للهدايا)',
                style: TextStyle(fontWeight: FontWeight.bold, fontSize: 18)),
          ),
          Expanded(
            child: ListView.builder(
              padding: const EdgeInsets.symmetric(horizontal: 16),
              itemCount: rows.length,
              itemBuilder: (_, i) {
                final r = rows[i];
                final me = r.key == s.name;
                return Container(
                  margin: const EdgeInsets.only(bottom: 10),
                  padding: const EdgeInsets.all(12),
                  decoration: BoxDecoration(
                    color: me ? kAccent.withOpacity(0.25) : kCard.withOpacity(0.9),
                    borderRadius: BorderRadius.circular(16),
                  ),
                  child: Row(children: [
                    SizedBox(
                      width: 40,
                      child: i < 3
                          ? Image.asset(
                              'assets/images/room_leaderboard/top${i + 1}.png',
                              width: 36)
                          : Text('${i + 1}',
                              textAlign: TextAlign.center,
                              style: const TextStyle(
                                  fontWeight: FontWeight.bold, color: kTextDim)),
                    ),
                    const SizedBox(width: 8),
                    _avatar(r.key, size: 40),
                    const SizedBox(width: 12),
                    Expanded(
                        child: Text(me ? '${r.key} (أنت)' : r.key,
                            style: const TextStyle(fontWeight: FontWeight.bold))),
                    Image.asset('assets/images/room_leaderboard/coin_icon.png',
                        width: 18),
                    const SizedBox(width: 4),
                    Text('${r.value}', style: const TextStyle(color: kGold)),
                  ]),
                );
              },
            ),
          ),
        ]),
      ),
    ]);
  }
}

// ───────────────────────── حسابي ─────────────────────────
class MePage extends StatelessWidget {
  const MePage({super.key});

  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    Widget tile(String svg, String title, Widget page, {String? sub}) => ListTile(
          leading: SvgPicture.asset(svg,
              width: 26,
              height: 26,
              colorFilter: const ColorFilter.mode(kAccent, BlendMode.srcIn)),
          title: Text(title),
          subtitle: sub == null ? null : Text(sub),
          trailing: const Icon(Icons.chevron_left),
          onTap: () =>
              Navigator.push(context, MaterialPageRoute(builder: (_) => page)),
        );

    return SafeArea(
      child: ListView(padding: const EdgeInsets.all(16), children: [
        Row(children: [
          _avatar(s.name, size: 72),
          const SizedBox(width: 16),
          Expanded(
            child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
              Text(s.name,
                  style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
              const SizedBox(height: 4),
              Text(s.bio.isEmpty ? 'مفيش نبذة' : s.bio,
                  style: const TextStyle(color: kTextDim)),
              const SizedBox(height: 6),
              Wrap(spacing: 8, children: [
                Chip(label: Text('مستوى ${s.level}')),
                if (s.vip > 0) Chip(label: Text('VIP ${s.vip}')),
              ]),
            ]),
          ),
        ]),
        const SizedBox(height: 16),
        Row(children: [
          Expanded(child: _stat('assets/icons/v_coin.png', 'العملات', s.coins)),
          const SizedBox(width: 12),
          Expanded(child: _stat('assets/icons/diamond.png', 'الألماس', s.diamonds)),
        ]),
        const SizedBox(height: 12),
        tile('assets/icons/calendar-icon.svg', 'المكافأة اليومية', const DailyRewardPage(),
            sub: s.canClaimDaily ? 'متاحة الآن' : 'خدتها النهاردة'),
        tile('assets/icons/store_icon.svg', 'متجر العملات', const CoinStorePage()),
        tile('assets/icons/vip_icon.svg', 'المستوى و VIP', const LevelVipPage()),
        tile('assets/icons/backpack_icon.svg', 'تحويل الألماس', const ExchangePage()),
        tile('assets/icons/profile-icon.svg', 'تعديل الملف الشخصي', const EditProfilePage()),
        tile('assets/icons/room_option.svg', 'الإعدادات', const SettingsPage()),
      ]),
    );
  }

  Widget _stat(String icon, String label, int v) => Container(
        padding: const EdgeInsets.all(14),
        decoration:
            BoxDecoration(color: kCard, borderRadius: BorderRadius.circular(16)),
        child: Row(children: [
          Image.asset(icon, width: 30, height: 30),
          const SizedBox(width: 10),
          Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
            Text(label, style: const TextStyle(color: kTextDim, fontSize: 12)),
            Text('$v',
                style: const TextStyle(
                    fontWeight: FontWeight.bold, fontSize: 18, color: kGold)),
          ]),
        ]),
      );
}

// ───────────────────────── المكافأة اليومية ─────────────────────────
class DailyRewardPage extends StatelessWidget {
  const DailyRewardPage({super.key});
  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    return Scaffold(
      appBar: AppBar(title: const Text('المكافأة اليومية')),
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: Column(mainAxisSize: MainAxisSize.min, children: [
            Image.asset('assets/icons/gift-chessbox.png', width: 120),
            const SizedBox(height: 16),
            Text('أيام متتالية: ${s.streak}',
                style: const TextStyle(fontSize: 16)),
            const SizedBox(height: 4),
            const Text('كل يوم متتالي بيزود المكافأة لحد 7 أيام',
                style: TextStyle(color: kTextDim)),
            const SizedBox(height: 24),
            ElevatedButton(
              onPressed: s.canClaimDaily
                  ? () {
                      final r = s.claimDaily();
                      toast(context, 'حصلت على $r عملة');
                    }
                  : null,
              child: Text(s.canClaimDaily ? 'استلم المكافأة' : 'ارجع بكرة'),
            ),
          ]),
        ),
      ),
    );
  }
}

// ───────────────────────── متجر العملات ─────────────────────────
class CoinStorePage extends StatelessWidget {
  const CoinStorePage({super.key});
  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    const plans = [500, 1500, 5000, 15000];
    return Scaffold(
      appBar: AppBar(title: const Text('متجر العملات')),
      body: ListView(padding: const EdgeInsets.all(16), children: [
        ClipRRect(
          borderRadius: BorderRadius.circular(16),
          child: Image.asset('assets/images/shop_banner1.png', fit: BoxFit.cover),
        ),
        const SizedBox(height: 8),
        const Text('نسخة تجريبية محلية: الشحن مجاني ومفيش دفع حقيقي.',
            style: TextStyle(color: kTextDim, fontSize: 12)),
        const SizedBox(height: 12),
        for (final p in plans)
          Container(
            margin: const EdgeInsets.only(bottom: 10),
            padding: const EdgeInsets.all(14),
            decoration:
                BoxDecoration(color: kCard, borderRadius: BorderRadius.circular(16)),
            child: Row(children: [
              Image.asset('assets/icons/v_coin.png', width: 32),
              const SizedBox(width: 12),
              Text('$p عملة',
                  style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
              const Spacer(),
              SizedBox(
                width: 110,
                child: ElevatedButton(
                  onPressed: () {
                    s.addCoins(p);
                    toast(context, 'اتضافت $p عملة');
                  },
                  child: const Text('احصل'),
                ),
              ),
            ]),
          ),
      ]),
    );
  }
}

// ───────────────────────── المستوى و VIP ─────────────────────────
class LevelVipPage extends StatelessWidget {
  const LevelVipPage({super.key});
  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    const tiers = [
      [1, 5000],
      [2, 20000],
      [3, 60000],
    ];
    return Scaffold(
      appBar: AppBar(title: const Text('المستوى و VIP')),
      body: ListView(padding: const EdgeInsets.all(16), children: [
        Container(
          padding: const EdgeInsets.all(16),
          decoration:
              BoxDecoration(color: kCard, borderRadius: BorderRadius.circular(16)),
          child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
            Text('المستوى ${s.level}',
                style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
            const SizedBox(height: 10),
            LinearProgressIndicator(
                value: s.levelProgress,
                minHeight: 10,
                borderRadius: BorderRadius.circular(8),
                color: kAccent),
            const SizedBox(height: 6),
            Text('${s.xp % 500} / 500 نقطة خبرة',
                style: const TextStyle(color: kTextDim, fontSize: 12)),
            const SizedBox(height: 4),
            const Text('الخبرة بتزيد بدخول الغرف وإرسال الهدايا',
                style: TextStyle(color: kTextDim, fontSize: 12)),
          ]),
        ),
        const SizedBox(height: 16),
        for (final t in tiers)
          Container(
            margin: const EdgeInsets.only(bottom: 10),
            padding: const EdgeInsets.all(14),
            decoration:
                BoxDecoration(color: kCard, borderRadius: BorderRadius.circular(16)),
            child: Row(children: [
              SvgPicture.asset('assets/icons/crown.svg', width: 30, height: 30),
              const SizedBox(width: 12),
              Text('VIP ${t[0]}',
                  style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
              const Spacer(),
              s.vip >= t[0]
                  ? const Text('مفعّل', style: TextStyle(color: kGold))
                  : SizedBox(
                      width: 120,
                      child: ElevatedButton(
                        onPressed: () {
                          if (t[0] > s.vip + 1) {
                            toast(context, 'فعّل المستوى اللي قبله الأول');
                          } else if (!s.buyVip(t[0], t[1])) {
                            toast(context, 'رصيدك مش كفاية');
                          } else {
                            toast(context, 'تم تفعيل VIP ${t[0]}');
                          }
                        },
                        child: Text('${t[1]}'),
                      ),
                    ),
            ]),
          ),
      ]),
    );
  }
}

// ───────────────────────── تحويل الألماس ─────────────────────────
class ExchangePage extends StatefulWidget {
  const ExchangePage({super.key});
  @override
  State<ExchangePage> createState() => _ExchangePageState();
}

class _ExchangePageState extends State<ExchangePage> {
  final _c = TextEditingController();
  @override
  void dispose() {
    _c.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    return Scaffold(
      appBar: AppBar(title: const Text('تحويل الألماس')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(children: [
          Text('رصيد الألماس: ${s.diamonds}', style: const TextStyle(fontSize: 16)),
          const SizedBox(height: 4),
          const Text('كل 10 ألماس = 8 عملات', style: TextStyle(color: kTextDim)),
          const SizedBox(height: 16),
          TextField(
            controller: _c,
            keyboardType: TextInputType.number,
            decoration: const InputDecoration(hintText: 'كمية الألماس'),
          ),
          const SizedBox(height: 16),
          ElevatedButton(
            onPressed: () {
              final v = int.tryParse(_c.text.trim()) ?? 0;
              if (s.exchangeDiamonds(v)) {
                _c.clear();
                toast(context, 'تم التحويل');
              } else {
                toast(context, 'كمية غير صحيحة أو رصيد غير كافي');
              }
            },
            child: const Text('حوّل'),
          ),
          const SizedBox(height: 24),
          OutlinedButton(
            onPressed: () {
              s.addDiamonds(100);
              toast(context, 'اتضافت 100 ألماس تجريبية');
            },
            child: const Text('إضافة 100 ألماس (تجريبي)'),
          ),
        ]),
      ),
    );
  }
}

// ───────────────────────── تعديل الملف الشخصي ─────────────────────────
class EditProfilePage extends StatefulWidget {
  const EditProfilePage({super.key});
  @override
  State<EditProfilePage> createState() => _EditProfilePageState();
}

class _EditProfilePageState extends State<EditProfilePage> {
  late final TextEditingController _n;
  late final TextEditingController _b;
  bool _init = false;

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    if (_init) return;
    final s = StoreScope.of(context);
    _n = TextEditingController(text: s.name);
    _b = TextEditingController(text: s.bio);
    _init = true;
  }

  @override
  void dispose() {
    _n.dispose();
    _b.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    return Scaffold(
      appBar: AppBar(title: const Text('تعديل الملف الشخصي')),
      body: ListView(padding: const EdgeInsets.all(16), children: [
        Center(child: _avatar(_n.text, size: 88)),
        const SizedBox(height: 16),
        TextField(
            controller: _n,
            maxLength: 20,
            onChanged: (_) => setState(() {}),
            decoration: const InputDecoration(hintText: 'الاسم')),
        const SizedBox(height: 8),
        TextField(
            controller: _b,
            maxLength: 80,
            maxLines: 2,
            decoration: const InputDecoration(hintText: 'نبذة عنك')),
        const SizedBox(height: 16),
        ElevatedButton(
          onPressed: () {
            s.updateProfile(_n.text, _b.text);
            Navigator.pop(context);
          },
          child: const Text('حفظ'),
        ),
      ]),
    );
  }
}

// ───────────────────────── الإعدادات ─────────────────────────
class SettingsPage extends StatelessWidget {
  const SettingsPage({super.key});
  @override
  Widget build(BuildContext context) {
    final s = StoreScope.of(context);
    return Scaffold(
      appBar: AppBar(title: const Text('الإعدادات')),
      body: ListView(children: [
        SwitchListTile(
          title: const Text('الصوت'),
          value: s.sound,
          onChanged: s.setSound,
        ),
        ListTile(
          title: const Text('مسح كل البيانات'),
          subtitle: const Text('يرجّع الرصيد والغرف والحساب للوضع الأول'),
          trailing: const Icon(Icons.delete_outline, color: Colors.redAccent),
          onTap: () async {
            final ok = await showDialog<bool>(
              context: context,
              builder: (ctx) => AlertDialog(
                title: const Text('تأكيد'),
                content: const Text('هتتمسح كل بياناتك المحلية. متأكد؟'),
                actions: [
                  TextButton(
                      onPressed: () => Navigator.pop(ctx, false),
                      child: const Text('إلغاء')),
                  TextButton(
                      onPressed: () => Navigator.pop(ctx, true),
                      child: const Text('امسح')),
                ],
              ),
            );
            if (ok == true) {
              await s.resetAll();
              if (context.mounted) toast(context, 'تم المسح');
            }
          },
        ),
        const AboutListTile(
          applicationName: 'Voxa Party',
          applicationVersion: '1.0.0',
          aboutBoxChildren: [Text('نسخة محلية بالكامل، بدون خادم ولا إنترنت.')],
        ),
      ]),
    );
  }
}
````
