# Piyo-Wallet-Android-
Carteira Digital 

# PIYO WALLET 💳

### A tua carteira digital, simples, segura e inteligente.

PIYO WALLET é um projeto de carteira digital desenvolvido para facilitar a gestão de moedas e transações financeiras através de dispositivos Android.

## 🚀 Funcionalidades

- Gestão de múltiplas moedas.
- Carteiras em AOA, USD, EUR, MZN e ZAR.
- Conversor de moedas.
- Taxa de conversão configurável de 3%.
- Histórico de transações.
- Registo e autenticação de utilizadores.
- Interface moderna e intuitiva.
- Compatibilidade com Android.

## 📱 Plataforma

- Android APK
- Compatibilidade com dispositivos de 3 GB de RAM.
- Interface adaptável.

## 🔐 Segurança

A segurança dos utilizadores é uma prioridade. As funcionalidades financeiras reais serão implementadas com autenticação, proteção de dados e integrações devidamente autorizadas.

## 🛠️ Estado do projeto

Em desenvolvimento.

## 👨‍💻 Desenvolvedor

**Nesterinfo9**

## ©️ PIYO WALLET
Todos os direitos reservados.
Lib/main.dart

import 'package:flutter/material.dart';

void main() {
  runApp(const PiyoWallet());
}

class PiyoWallet extends StatelessWidget {
  const PiyoWallet({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'PIYO WALLET',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF123B70),
        ),
        useMaterial3: true,
      ),
      home: const WalletHome(),
    );
  }
}

class WalletHome extends StatelessWidget {
  const WalletHome({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFFF3F5F9),
      appBar: AppBar(
        backgroundColor: const Color(0xFF123B70),
        foregroundColor: Colors.white,
        title: const Text(
          'PIYO WALLET',
          style: TextStyle(
            fontWeight: FontWeight.bold,
            letterSpacing: 1.5,
          ),
        ),
        actions: const [
          Padding(
            padding: EdgeInsets.only(right: 16),
            child: Icon(Icons.notifications_none),
          ),
        ],
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(18),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'Bem-vindo à PIYO WALLET',
              style: TextStyle(
                fontSize: 22,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 18),

            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(22),
              decoration: BoxDecoration(
                color: const Color(0xFF123B70),
                borderRadius: BorderRadius.circular(20),
              ),
              child: const Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    'SALDO DISPONÍVEL',
                    style: TextStyle(color: Colors.white70),
                  ),
                  SizedBox(height: 12),
                  Text(
                    '0,00 Kz',
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 32,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  SizedBox(height: 16),
                  Text(
                    'PIYO WALLET • AOA',
                    style: TextStyle(color: Colors.white70),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 28),

            const Text(
              'Operações',
              style: TextStyle(
                fontSize: 20,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 16),

            Row(
              children: [
                Expanded(
                  child: operationButton(
                    Icons.add_circle_outline,
                    'Adicionar',
                    () => showMessage(context, 'Adicionar saldo'),
                  ),
                ),
                Expanded(
                  child: operationButton(
                    Icons.send,
                    'Enviar',
                    () => showMessage(context, 'Enviar dinheiro'),
                  ),
                ),
                Expanded(
                  child: operationButton(
                    Icons.swap_horiz,
                    'Converter',
                    () => showMessage(context, 'Conversor de moedas'),
                  ),
                ),
              ],
            ),

            const SizedBox(height: 30),

            const Text(
              'Moedas disponíveis',
              style: TextStyle(
                fontSize: 20,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 12),

            currencyTile('AOA', 'Kwanza angolano'),
            currencyTile('USD', 'Dólar americano'),
            currencyTile('EUR', 'Euro'),
            currencyTile('MZN', 'Metical moçambicano'),
            currencyTile('ZAR', 'Rand sul-africano'),

            const SizedBox(height: 25),

            const Text(
              'Histórico de transações',
              style: TextStyle(
                fontSize: 20,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 12),

            const Card(
              child: ListTile(
                leading: Icon(
                  Icons.history,
                  color: Color(0xFF123B70),
                ),
                title: Text('Sem transações'),
                subtitle: Text('As tuas operações aparecerão aqui.'),
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget operationButton(
    IconData icon,
    String label,
    VoidCallback action,
  ) {
    return Column(
      children: [
        IconButton(
          onPressed: action,
          icon: Icon(icon, size: 30),
          color: const Color(0xFF123B70),
        ),
        Text(
          label,
          style: const TextStyle(fontSize: 12),
        ),
      ],
    );
  }

  Widget currencyTile(String code, String name) {
    return Card(
      child: ListTile(
        leading: CircleAvatar(
          backgroundColor: const Color(0xFFE4ECF7),
          child: Text(
            code,
            style: const TextStyle(
              color: Color(0xFF123B70),
              fontWeight: FontWeight.bold,
              fontSize: 11,
            ),
          ),
        ),
        title: Text(name),
        trailing: Text(
          code,
          style: const TextStyle(fontWeight: FontWeight.bold),
        ),
      ),
    );
  }

  void showMessage(BuildContext context, String message) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('$message — em desenvolvimento.')),
    );
  }
}
