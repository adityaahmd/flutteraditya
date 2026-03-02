Flutter Plugin PubDev

Praktikum Menerapkan Plugin di Project Flutter


Nama: Aditya Ahmad
Project: flutter_plugin_pubdev

Deskripsi

Praktikum ini bertujuan untuk memahami cara menambahkan dan menggunakan plugin dari pub.dev pada project Flutter. Plugin yang digunakan adalah auto_size_text, yang berfungsi untuk membuat teks menyesuaikan ukuran secara otomatis agar tidak terjadi overflow.

Langkah-Langkah Praktikum
1️. Membuat Project Baru
    flutter create flutter_plugin_pubdev

    Project kemudian diunggah ke GitHub dengan nama repository yang sama.

2️. Menambahkan Plugin
    flutter pub add auto_size_text

    Setelah berhasil, pada file pubspec.yaml muncul:

    dependencies:
    auto_size_text: ^3.0.0

    Plugin ini memungkinkan teks menyesuaikan ukuran secara otomatis terhadap lebar container.

3️. Membuat Custom Widget

    Buat file:

    lib/red_text_widget.dart

    Isi file:

    import 'package:flutter/material.dart';
    import 'package:auto_size_text/auto_size_text.dart';

    class RedTextWidget extends StatelessWidget {
    final String text;

    const RedTextWidget({
        Key? key,
        required this.text,
    }) : super(key: key);

    @override
    Widget build(BuildContext context) {
        return AutoSizeText(
        text,
        style: const TextStyle(
            color: Colors.red,
            fontSize: 14,
        ),
        maxLines: 2,
        overflow: TextOverflow.ellipsis,
        );
    }
    }

    Widget ini menerima parameter text dan menampilkan teks berwarna merah yang otomatis menyesuaikan ukuran.

4. Menggunakan Widget di main.dart

    Tambahkan:

    import 'red_text_widget.dart';

    Kemudian di bagian children::

    Container(
    color: Colors.yellowAccent,
    width: 50,
    child: const RedTextWidget(
        text: 'You have pushed the button this many times:',
    ),
    ),

    Container(
    color: Colors.greenAccent,
    width: 100,
    child: const Text(
        'You have pushed the button this many times:',
    ),
    ),


🔗 Push ke GitHub
git add .
git commit -m "Dokumentasi praktikum plugin auto_size_text"
git push origin main