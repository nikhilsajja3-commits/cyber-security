import 'package:flutter/material.dart';

void main() {
  runApp(const CyberSafetyApp());
}

class CyberSafetyApp extends StatelessWidget {
  const CyberSafetyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Cyber Safety',
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF1565C0),
        ),
        scaffoldBackgroundColor: const Color(0xFFF5F8FC),
        fontFamily: 'Roboto',
      ),
      home: const HomeScreen(),
    );
  }
}

// ============================================================
// HOME SCREEN
// ============================================================

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFFF5F8FC),
      appBar: AppBar(
        backgroundColor: Colors.white,
        elevation: 0,
        title: const Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              'Cyber Safety',
              style: TextStyle(
                fontSize: 21,
                fontWeight: FontWeight.bold,
                color: Color(0xFF1565C0),
              ),
            ),
            Text(
              'Think Before You Trust',
              style: TextStyle(
                fontSize: 12,
                color: Colors.grey,
              ),
            ),
          ],
        ),
        actions: [
          IconButton(
            onPressed: () {},
            icon: const Icon(
              Icons.notifications_none_rounded,
              color: Color(0xFF1565C0),
            ),
          ),
        ],
      ),
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.fromLTRB(20, 18, 20, 30),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              const Text(
                'Stay Safe Online 👋',
                style: TextStyle(
                  fontSize: 28,
                  fontWeight: FontWeight.bold,
                  color: Color(0xFF172033),
                ),
              ),
              const SizedBox(height: 7),
              Text(
                'Learn how to identify scams, protect your information, '
                'and respond safely to digital fraud.',
                style: TextStyle(
                  fontSize: 15,
                  height: 1.5,
                  color: Colors.grey.shade700,
                ),
              ),

              const SizedBox(height: 22),

              // SCAM CHECK CARD
              Container(
                width: double.infinity,
                padding: const EdgeInsets.all(22),
                decoration: BoxDecoration(
                  gradient: const LinearGradient(
                    colors: [
                      Color(0xFF1565C0),
                      Color(0xFF1976D2),
                    ],
                    begin: Alignment.topLeft,
                    end: Alignment.bottomRight,
                  ),
                  borderRadius: BorderRadius.circular(24),
                  boxShadow: [
                    BoxShadow(
                      color: const Color(0xFF1565C0).withOpacity(0.20),
                      blurRadius: 18,
                      offset: const Offset(0, 8),
                    ),
                  ],
                ),
                child: Row(
                  children: [
                    Container(
                      width: 58,
                      height: 58,
                      decoration: BoxDecoration(
                        color: Colors.white.withOpacity(0.16),
                        borderRadius: BorderRadius.circular(18),
                      ),
                      child: const Icon(
                        Icons.shield_outlined,
                        color: Colors.white,
                        size: 32,
                      ),
                    ),
                    const SizedBox(width: 16),
                    const Expanded(
                      child: Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          Text(
                            'SCAM CHECK',
                            style: TextStyle(
                              color: Colors.white,
                              fontSize: 21,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                          SizedBox(height: 4),
                          Text(
                            'Not sure if something is a scam?',
                            style: TextStyle(
                              color: Colors.white70,
                              fontSize: 13,
                            ),
                          ),
                        ],
                      ),
                    ),
                    ElevatedButton(
                      onPressed: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) => const ScamCheckScreen(),
                          ),
                        );
                      },
                      style: ElevatedButton.styleFrom(
                        backgroundColor: Colors.white,
                        foregroundColor: const Color(0xFF1565C0),
                        elevation: 0,
                        padding: const EdgeInsets.symmetric(
                          horizontal: 15,
                          vertical: 11,
                        ),
                        shape: RoundedRectangleBorder(
                          borderRadius: BorderRadius.circular(14),
                        ),
                      ),
                      child: const Text(
                        'Check Now',
                        style: TextStyle(
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                    ),
                  ],
                ),
              ),

              const SizedBox(height: 28),

              const Text(
                'Explore Safety',
                style: TextStyle(
                  fontSize: 21,
                  fontWeight: FontWeight.bold,
                  color: Color(0xFF172033),
                ),
              ),

              const SizedBox(height: 14),

              // ROW 1
              Row(
                children: [
                  Expanded(
                    child: _FeatureCard(
                      icon: Icons.warning_amber_rounded,
                      title: 'Common Scams',
                      subtitle: 'Learn the warning signs',
                      onTap: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) => const CommonScamsScreen(),
                          ),
                        );
                      },
                    ),
                  ),
                  const SizedBox(width: 14),
                  Expanded(
                    child: _FeatureCard(
                      icon: Icons.security_rounded,
                      title: 'Safety Hub',
                      subtitle: 'Protect your digital life',
                      onTap: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) => const SafetyHubScreen(),
                          ),
                        );
                      },
                    ),
                  ),
                ],
              ),

              const SizedBox(height: 14),

              // ROW 2
              Row(
                children: [
                  Expanded(
                    child: _FeatureCard(
                      icon: Icons.psychology_rounded,
                      title: 'Scam Simulator',
                      subtitle: 'Practice spotting scams',
                      onTap: () {},
                    ),
                  ),
                  const SizedBox(width: 14),
                  Expanded(
                    child: _FeatureCard(
                      icon: Icons.quiz_rounded,
                      title: 'Safety Quiz',
                      subtitle: 'Test your knowledge',
                      onTap: () {},
                    ),
                  ),
                ],
              ),

              const SizedBox(height: 24),

              // ALREADY SCAMMED CARD
              Container(
                width: double.infinity,
                padding: const EdgeInsets.all(18),
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(20),
                  border: Border.all(
                    color: const Color(0xFFE2E8F0),
                  ),
                ),
                child: Row(
                  children: [
                    Container(
                      width: 48,
                      height: 48,
                      decoration: BoxDecoration(
                        color: const Color(0xFFFFF3E0),
                        borderRadius: BorderRadius.circular(15),
                      ),
                      child: const Icon(
                        Icons.support_agent_rounded,
                        color: Color(0xFFEF6C00),
                        size: 27,
                      ),
                    ),
                    const SizedBox(width: 14),
                    const Expanded(
                      child: Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          Text(
                            'Already been scammed?',
                            style: TextStyle(
                              fontSize: 16,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                          SizedBox(height: 4),
                          Text(
                            'Stay calm. Learn what to do next.',
                            style: TextStyle(
                              fontSize: 13,
                              color: Colors.grey,
                            ),
                          ),
                        ],
                      ),
                    ),
                    const Icon(
                      Icons.arrow_forward_ios_rounded,
                      size: 16,
                      color: Colors.grey,
                    ),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class _FeatureCard extends StatelessWidget {
  final IconData icon;
  final String title;
  final String subtitle;
  final VoidCallback onTap;

  const _FeatureCard({
    required this.icon,
    required this.title,
    required this.subtitle,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return Material(
      color: Colors.white,
      borderRadius: BorderRadius.circular(20),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(20),
        child: Container(
          padding: const EdgeInsets.all(17),
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(20),
            border: Border.all(
              color: const Color(0xFFE4EAF1),
            ),
          ),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Container(
                width: 46,
                height: 46,
                decoration: BoxDecoration(
                  color: const Color(0xFFEAF3FF),
                  borderRadius: BorderRadius.circular(14),
                ),
                child: Icon(
                  icon,
                  color: const Color(0xFF1565C0),
                  size: 25,
                ),
              ),
              const SizedBox(height: 14),
              Text(
                title,
                style: const TextStyle(
                  fontSize: 15,
                  fontWeight: FontWeight.bold,
                  color: Color(0xFF172033),
                ),
              ),
              const SizedBox(height: 5),
              Text(
                subtitle,
                style: TextStyle(
                  fontSize: 12,
                  height: 1.3,
                  color: Colors.grey.shade600,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// ============================================================
// COMMON SCAMS
// ============================================================

class CommonScamsScreen extends StatelessWidget {
  const CommonScamsScreen({super.key});

  final List<Map<String, dynamic>> scams = const [
    {
      'icon': Icons.sms_outlined,
      'title': 'OTP & Verification Scams',
      'subtitle': 'Fake verification and account alerts',
      'description':
          'Scammers pretend to be banks, apps, delivery companies, or other trusted services and ask for OTPs or verification codes.',
      'warning':
          'Someone asks for your OTP, PIN, password, or verification code.',
      'safety':
          'Never share an OTP or verification code with anyone. Genuine support staff should not ask for it.',
    },
    {
      'icon': Icons.account_balance_wallet_outlined,
      'title': 'UPI & Payment Scams',
      'subtitle': 'Fake payment requests and QR scams',
      'description':
          'Scammers may send fake payment requests, QR codes, or instructions designed to make you send money.',
      'warning':
          'You are asked to enter your UPI PIN to receive money.',
      'safety':
          'A UPI PIN is generally used to authorize payments, not to receive money.',
    },
    {
      'icon': Icons.support_agent_outlined,
      'title': 'Fake Customer Care',
      'subtitle': 'Impersonation of support teams',
      'description':
          'Fraudsters pretend to be customer-care representatives and may ask you to install apps or share sensitive information.',
      'warning':
          'An unknown person offers to fix your account and asks for remote access.',
      'safety':
          'Find customer-care details through the company’s official website or app.',
    },
    {
      'icon': Icons.work_outline,
      'title': 'Fake Job & Internship Scams',
      'subtitle': 'Fraudulent employment offers',
      'description':
          'Scammers may offer attractive jobs or internships and then ask for registration fees, deposits, or sensitive information.',
      'warning':
          'A job offer demands money before employment.',
      'safety':
          'Research the organization and verify job details using official sources.',
    },
    {
      'icon': Icons.trending_up_rounded,
      'title': 'Investment Scams',
      'subtitle': 'Fake profits and unrealistic returns',
      'description':
          'Fraudsters may promise guaranteed profits or pressure people into transferring money quickly.',
      'warning':
          'Someone guarantees unusually high or risk-free returns.',
      'safety':
          'Do independent research and never invest because someone is pressuring you.',
    },
    {
      'icon': Icons.link_rounded,
      'title': 'Phishing & Fake Links',
      'subtitle': 'Dangerous websites and messages',
      'description':
          'Phishing messages imitate trusted organizations and use links designed to steal passwords, banking information, or personal data.',
      'warning':
          'A message creates urgency and asks you to click a link immediately.',
      'safety':
          'Check the website address and access important services through their official app or website.',
    },
    {
      'icon': Icons.people_outline,
      'title': 'Social Media Scams',
      'subtitle': 'Fake profiles and account takeovers',
      'description':
          'Scammers use fake profiles, compromised accounts, giveaways, or emotional stories to trick users.',
      'warning':
          'A friend’s account suddenly asks you for money or sensitive information.',
      'safety':
          'Verify unusual requests using another communication method.',
    },
    {
      'icon': Icons.shopping_bag_outlined,
      'title': 'Online Shopping Scams',
      'subtitle': 'Fake stores and products',
      'description':
          'Fraudulent sellers may advertise products at unrealistic prices and disappear after receiving payment.',
      'warning':
          'An unknown website offers expensive products at extremely low prices.',
      'safety':
          'Check seller information, reviews, website details, and payment options before buying.',
    },
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Common Scams',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        backgroundColor: Colors.white,
      ),
      body: ListView.builder(
        padding: const EdgeInsets.all(20),
        itemCount: scams.length,
        itemBuilder: (context, index) {
          final scam = scams[index];

          return _CommonScamCard(
            icon: scam['icon'],
            title: scam['title'],
            subtitle: scam['subtitle'],
            onTap: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (context) => ScamInformationScreen(
                    title: scam['title'],
                    subtitle: scam['subtitle'],
                    description: scam['description'],
                    warning: scam['warning'],
                    safety: scam['safety'],
                    icon: scam['icon'],
                  ),
                ),
              );
            },
          );
        },
      ),
    );
  }
}

class _CommonScamCard extends StatelessWidget {
  final IconData icon;
  final String title;
  final String subtitle;
  final VoidCallback onTap;

  const _CommonScamCard({
    required this.icon,
    required this.title,
    required this.subtitle,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 0,
      margin: const EdgeInsets.only(bottom: 14),
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(20),
        side: const BorderSide(
          color: Color(0xFFE3EAF2),
        ),
      ),
      child: InkWell(
        borderRadius: BorderRadius.circular(20),
        onTap: onTap,
        child: Padding(
          padding: const EdgeInsets.all(17),
          child: Row(
            children: [
              Container(
                width: 52,
                height: 52,
                decoration: BoxDecoration(
                  color: const Color(0xFFEAF3FF),
                  borderRadius: BorderRadius.circular(16),
                ),
                child: Icon(
                  icon,
                  color: const Color(0xFF1565C0),
                  size: 27,
                ),
              ),
              const SizedBox(width: 15),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      title,
                      style: const TextStyle(
                        fontSize: 16,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                    const SizedBox(height: 5),
                    Text(
                      subtitle,
                      style: TextStyle(
                        fontSize: 13,
                        color: Colors.grey.shade600,
                      ),
                    ),
                  ],
                ),
              ),
              const Icon(
                Icons.arrow_forward_ios_rounded,
                size: 16,
                color: Colors.grey,
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class ScamInformationScreen extends StatelessWidget {
  final String title;
  final String subtitle;
  final String description;
  final String warning;
  final String safety;
  final IconData icon;

  const ScamInformationScreen({
    super.key,
    required this.title,
    required this.subtitle,
    required this.description,
    required this.warning,
    required this.safety,
    required this.icon,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Scam Information',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        backgroundColor: Colors.white,
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(20),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Center(
              child: Container(
                width: 76,
                height: 76,
                decoration: BoxDecoration(
                  color: const Color(0xFFEAF3FF),
                  borderRadius: BorderRadius.circular(24),
                ),
                child: Icon(
                  icon,
                  size: 40,
                  color: const Color(0xFF1565C0),
                ),
              ),
            ),
            const SizedBox(height: 20),
            Text(
              title,
              textAlign: TextAlign.center,
              style: const TextStyle(
                fontSize: 25,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 7),
            Center(
              child: Text(
                subtitle,
                textAlign: TextAlign.center,
                style: TextStyle(
                  fontSize: 14,
                  color: Colors.grey.shade600,
                ),
              ),
            ),
            const SizedBox(height: 28),

            _InfoSection(
              title: 'What is it?',
              icon: Icons.info_outline_rounded,
              text: description,
            ),

            const SizedBox(height: 15),

            _InfoSection(
              title: 'Warning Sign',
              icon: Icons.warning_amber_rounded,
              text: warning,
              iconColor: const Color(0xFFEF6C00),
            ),

            const SizedBox(height: 15),

            _InfoSection(
              title: 'How to Stay Safe',
              icon: Icons.shield_outlined,
              text: safety,
              iconColor: const Color(0xFF2E7D32),
            ),

            const SizedBox(height: 22),

            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(18),
              decoration: BoxDecoration(
                color: const Color(0xFF172033),
                borderRadius: BorderRadius.circular(20),
              ),
              child: const Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Icon(
                    Icons.shield_rounded,
                    color: Colors.white,
                    size: 27,
                  ),
                  SizedBox(width: 13),
                  Expanded(
                    child: Text(
                      'Remember: Never let urgency or pressure force you into making a quick decision.',
                      style: TextStyle(
                        color: Colors.white,
                        height: 1.5,
                        fontSize: 14,
                      ),
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class _InfoSection extends StatelessWidget {
  final String title;
  final IconData icon;
  final String text;
  final Color iconColor;

  const _InfoSection({
    required this.title,
    required this.icon,
    required this.text,
    this.iconColor = const Color(0xFF1565C0),
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(18),
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(20),
        border: Border.all(
          color: const Color(0xFFE2E8F0),
        ),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            children: [
              Icon(icon, color: iconColor, size: 24),
              const SizedBox(width: 9),
              Text(
                title,
                style: const TextStyle(
                  fontSize: 17,
                  fontWeight: FontWeight.bold,
                ),
              ),
            ],
          ),
          const SizedBox(height: 12),
          Text(
            text,
            style: TextStyle(
              fontSize: 14,
              height: 1.55,
              color: Colors.grey.shade700,
            ),
          ),
        ],
      ),
    );
  }
}

// ============================================================
// SAFETY HUB
// ============================================================

class SafetyHubScreen extends StatelessWidget {
  const SafetyHubScreen({super.key});

  final List<Map<String, dynamic>> safetyCategories = const [
    {
      'icon': Icons.lock_outline_rounded,
      'title': 'Passwords & Accounts',
      'subtitle': 'Protect your accounts and login information',
      'description':
          'Strong account security helps prevent unauthorized access to your email, social media, banking, and other important accounts.',
      'tips': [
        'Use a different password for important accounts.',
        'Use long passwords that are difficult to guess.',
        'Never share your password or verification code.',
        'Turn on two-factor authentication when available.',
        'Review your account recovery email and phone number regularly.',
      ],
    },
    {
      'icon': Icons.phone_android_rounded,
      'title': 'Phone Security',
      'subtitle': 'Keep your smartphone protected',
      'description':
          'Your phone contains personal information, messages, photos, payment apps, and account access. Protect it like a digital wallet.',
      'tips': [
        'Use a screen lock such as a PIN, password, or biometric lock.',
        'Install apps only from trusted and official sources.',
        'Keep your phone and apps updated.',
        'Never give remote access to your phone to an unknown person.',
        'Remove apps that you no longer use or do not recognize.',
      ],
    },
    {
      'icon': Icons.account_balance_rounded,
      'title': 'UPI & Banking Safety',
      'subtitle': 'Protect your money and payment accounts',
      'description':
          'Financial scams often rely on urgency, fake payment requests, or attempts to obtain your PIN and OTP.',
      'tips': [
        'Never share your UPI PIN, ATM PIN, OTP, or banking password.',
        'Receiving money normally does not require entering your UPI PIN.',
        'Always check the recipient and amount before approving a payment.',
        'Do not approve unexpected UPI collect requests.',
        'If something feels wrong, contact your bank using official contact details.',
      ],
    },
    {
      'icon': Icons.link_rounded,
      'title': 'Links & Websites',
      'subtitle': 'Identify suspicious links and websites',
      'description':
          'Fake websites can look almost identical to genuine websites. A single careless click can expose personal or financial information.',
      'tips': [
        'Do not click unexpected links in messages or emails.',
        'Check the website address carefully before entering information.',
        'Be cautious when a message creates extreme urgency.',
        'Avoid downloading unknown files or applications.',
        'For important services, open the official app or type the known website address yourself.',
      ],
    },
    {
      'icon': Icons.people_outline_rounded,
      'title': 'Social Media Safety',
      'subtitle': 'Stay safe on social platforms',
      'description':
          'Social media scams may involve fake profiles, impersonation, account takeovers, or requests for money and personal information.',
      'tips': [
        'Use privacy settings to control who can see your information.',
        'Never share OTPs, passwords, or sensitive financial information.',
        'Verify unusual money requests through another communication method.',
        'Be careful when accepting requests from unknown accounts.',
        'Report and block suspicious accounts.',
      ],
    },
    {
      'icon': Icons.school_outlined,
      'title': 'Student Safety',
      'subtitle': 'Protect yourself from student-targeted scams',
      'description':
          'Students may be targeted through fake jobs, internships, scholarships, gaming offers, marketplace deals, and social media messages.',
      'tips': [
        'Research a company before accepting a job or internship.',
        'Never pay suspicious upfront fees for employment.',
        'Be careful with guaranteed earnings or unrealistic offers.',
        'Do not share unnecessary KYC or banking information.',
        'Verify scholarships, internships, and jobs through official sources.',
      ],
    },
    {
      'icon': Icons.elderly_outlined,
      'title': 'Senior Citizen Safety',
      'subtitle': 'Simple protection against common fraud',
      'description':
          'Scammers may use phone calls, fake customer support, banking messages, or impersonation to target senior citizens.',
      'tips': [
        'Never share an OTP, PIN, or password over the phone.',
        'Do not install an app because an unknown caller tells you to.',
        'Verify unexpected calls and messages independently.',
        'Ask a trusted family member for help when something feels suspicious.',
        'If money has already been transferred, contact the bank or payment provider immediately.',
      ],
    },
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Safety Hub',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        backgroundColor: Colors.white,
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.fromLTRB(20, 18, 20, 30),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // MAIN SAFETY BANNER
            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(23),
              decoration: BoxDecoration(
                gradient: const LinearGradient(
                  colors: [
                    Color(0xFF1565C0),
                    Color(0xFF0D47A1),
                  ],
                  begin: Alignment.topLeft,
                  end: Alignment.bottomRight,
                ),
                borderRadius: BorderRadius.circular(25),
                boxShadow: [
                  BoxShadow(
                    color: const Color(0xFF1565C0).withOpacity(0.20),
                    blurRadius: 18,
                    offset: const Offset(0, 8),
                  ),
                ],
              ),
              child: const Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Row(
                    children: [
                      Icon(
                        Icons.shield_rounded,
                        color: Colors.white,
                        size: 32,
                      ),
                      SizedBox(width: 12),
                      Text(
                        'THINK BEFORE YOU TRUST',
                        style: TextStyle(
                          color: Colors.white,
                          fontSize: 18,
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                    ],
                  ),
                  SizedBox(height: 18),
                  Text(
                    'STOP → CHECK → PROTECT',
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 23,
                      fontWeight: FontWeight.w900,
                    ),
                  ),
                  SizedBox(height: 11),
                  Text(
                    'Stop when something feels unusual. '
                    'Check the information independently. '
                    'Protect your money, accounts, and personal information.',
                    style: TextStyle(
                      color: Colors.white70,
                      fontSize: 14,
                      height: 1.5,
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 28),

            const Text(
              'Safety Categories',
              style: TextStyle(
                fontSize: 21,
                fontWeight: FontWeight.bold,
                color: Color(0xFF172033),
              ),
            ),

            const SizedBox(height: 7),

            Text(
              'Choose a topic to learn simple ways to stay protected.',
              style: TextStyle(
                fontSize: 14,
                color: Colors.grey.shade600,
              ),
            ),

            const SizedBox(height: 16),

            ...safetyCategories.map(
              (category) => Padding(
                padding: const EdgeInsets.only(bottom: 13),
                child: _SafetyHubCard(
                  icon: category['icon'],
                  title: category['title'],
                  subtitle: category['subtitle'],
                  onTap: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => SafetyDetailScreen(
                          icon: category['icon'],
                          title: category['title'],
                          description: category['description'],
                          tips: List<String>.from(category['tips']),
                        ),
                      ),
                    );
                  },
                ),
              ),
            ),

            const SizedBox(height: 10),

            // BOTTOM REMINDER
            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(20),
              decoration: BoxDecoration(
                color: Colors.white,
                borderRadius: BorderRadius.circular(20),
                border: Border.all(
                  color: const Color(0xFFE2E8F0),
                ),
              ),
              child: const Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Icon(
                    Icons.lightbulb_outline_rounded,
                    color: Color(0xFF1565C0),
                    size: 28,
                  ),
                  SizedBox(width: 13),
                  Expanded(
                    child: Text(
                      'Good digital safety is not about being afraid of technology. '
                      'It is about using technology carefully and confidently.',
                      style: TextStyle(
                        fontSize: 14,
                        height: 1.5,
                        color: Color(0xFF384152),
                        fontWeight: FontWeight.w500,
                      ),
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class _SafetyHubCard extends StatelessWidget {
  final IconData icon;
  final String title;
  final String subtitle;
  final VoidCallback onTap;

  const _SafetyHubCard({
    required this.icon,
    required this.title,
    required this.subtitle,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return Material(
      color: Colors.white,
      borderRadius: BorderRadius.circular(20),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(20),
        child: Container(
          padding: const EdgeInsets.all(17),
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(20),
            border: Border.all(
              color: const Color(0xFFE2E8F0),
            ),
          ),
          child: Row(
            children: [
              Container(
                width: 55,
                height: 55,
                decoration: BoxDecoration(
                  color: const Color(0xFFEAF3FF),
                  borderRadius: BorderRadius.circular(17),
                ),
                child: Icon(
                  icon,
                  color: const Color(0xFF1565C0),
                  size: 28,
                ),
              ),
              const SizedBox(width: 15),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      title,
                      style: const TextStyle(
                        fontSize: 16,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFF172033),
                      ),
                    ),
                    const SizedBox(height: 5),
                    Text(
                      subtitle,
                      style: TextStyle(
                        fontSize: 13,
                        height: 1.3,
                        color: Colors.grey.shade600,
                      ),
                    ),
                  ],
                ),
              ),
              const Icon(
                Icons.arrow_forward_ios_rounded,
                size: 16,
                color: Colors.grey,
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class SafetyDetailScreen extends StatelessWidget {
  final IconData icon;
  final String title;
  final String description;
  final List<String> tips;

  const SafetyDetailScreen({
    super.key,
    required this.icon,
    required this.title,
    required this.description,
    required this.tips,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Safety Guide',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        backgroundColor: Colors.white,
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.fromLTRB(20, 20, 20, 30),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Center(
              child: Container(
                width: 82,
                height: 82,
                decoration: BoxDecoration(
                  color: const Color(0xFFEAF3FF),
                  borderRadius: BorderRadius.circular(27),
                ),
                child: Icon(
                  icon,
                  color: const Color(0xFF1565C0),
                  size: 43,
                ),
              ),
            ),

            const SizedBox(height: 20),

            Center(
              child: Text(
                title,
                textAlign: TextAlign.center,
                style: const TextStyle(
                  fontSize: 25,
                  fontWeight: FontWeight.bold,
                  color: Color(0xFF172033),
                ),
              ),
            ),

            const SizedBox(height: 25),

            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(19),
              decoration: BoxDecoration(
                color: Colors.white,
                borderRadius: BorderRadius.circular(20),
                border: Border.all(
                  color: const Color(0xFFE2E8F0),
                ),
              ),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  const Row(
                    children: [
                      Icon(
                        Icons.info_outline_rounded,
                        color: Color(0xFF1565C0),
                        size: 24,
                      ),
                      SizedBox(width: 9),
                      Text(
                        'Why it matters',
                        style: TextStyle(
                          fontSize: 17,
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                    ],
                  ),
                  const SizedBox(height: 12),
                  Text(
                    description,
                    style: TextStyle(
                      fontSize: 14,
                      height: 1.55,
                      color: Colors.grey.shade700,
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 22),

            const Text(
              'What you should do',
              style: TextStyle(
                fontSize: 21,
                fontWeight: FontWeight.bold,
                color: Color(0xFF172033),
              ),
            ),

            const SizedBox(height: 14),

            ...List.generate(
              tips.length,
              (index) => Container(
                margin: const EdgeInsets.only(bottom: 12),
                padding: const EdgeInsets.all(16),
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(18),
                  border: Border.all(
                    color: const Color(0xFFE2E8F0),
                  ),
                ),
                child: Row(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Container(
                      width: 34,
                      height: 34,
                      alignment: Alignment.center,
                      decoration: BoxDecoration(
                        color: const Color(0xFFEAF3FF),
                        borderRadius: BorderRadius.circular(11),
                      ),
                      child: Text(
                        '${index + 1}',
                        style: const TextStyle(
                          color: Color(0xFF1565C0),
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                    ),
                    const SizedBox(width: 13),
                    Expanded(
                      child: Text(
                        tips[index],
                        style: TextStyle(
                          fontSize: 14,
                          height: 1.5,
                          color: Colors.grey.shade800,
                        ),
                      ),
                    ),
                  ],
                ),
              ),
            ),

            const SizedBox(height: 10),

            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(20),
              decoration: BoxDecoration(
                color: const Color(0xFF172033),
                borderRadius: BorderRadius.circular(21),
              ),
              child: const Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Icon(
                    Icons.shield_rounded,
                    color: Colors.white,
                    size: 29,
                  ),
                  SizedBox(width: 13),
                  Expanded(
                    child: Text(
                      'When in doubt, stop. Verify independently. '
                      'Never let someone pressure you into making a quick decision.',
                      style: TextStyle(
                        color: Colors.white,
                        fontSize: 14,
                        height: 1.5,
                        fontWeight: FontWeight.w500,
                      ),
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// ============================================================
// SCAM CHECK
// ============================================================

class ScamCheckScreen extends StatelessWidget {
  const ScamCheckScreen({super.key});

  final List<Map<String, dynamic>> scamTypes = const [
    {
      'icon': Icons.chat_outlined,
      'title': 'WhatsApp / SMS',
      'subtitle': 'Messages, OTPs and suspicious requests',
      'questions': [
        'Does the message ask for an OTP, PIN, password, or verification code?',
        'Does it create urgency or threaten that something will be blocked?',
        'Does it contain a suspicious link or attachment?',
        'Is the sender asking you to make a payment or share personal information?',
        'Have you independently verified the sender or organization?',
      ],
    },
    {
      'icon': Icons.phone_outlined,
      'title': 'Phone Call',
      'subtitle': 'Unknown callers and impersonation',
      'questions': [
        'Does the caller ask for an OTP, PIN, password, or verification code?',
        'Is the caller creating urgency or fear?',
        'Does the caller ask you to install an app or give remote access?',
        'Are they asking for money or sensitive personal information?',
        'Have you independently verified who is calling?',
      ],
    },
    {
      'icon': Icons.email_outlined,
      'title': 'Email',
      'subtitle': 'Phishing and fake email alerts',
      'questions': [
        'Does the email ask for a password, OTP, or financial information?',
        'Does it create urgency or threaten account closure?',
        'Does it contain an unexpected link or attachment?',
        'Does the email appear to impersonate an organization?',
        'Have you independently verified the sender?',
      ],
    },
    {
      'icon': Icons.language_outlined,
      'title': 'Website / Link',
      'subtitle': 'Suspicious websites and URLs',
      'questions': [
        'Does the website ask for sensitive information unexpectedly?',
        'Does the website create urgency or offer something unrealistic?',
        'Is the web address unfamiliar or suspicious?',
        'Did you reach the website through an unexpected message or link?',
        'Have you independently verified the website?',
      ],
    },
    {
      'icon': Icons.account_balance_wallet_outlined,
      'title': 'UPI / Payment',
      'subtitle': 'Payment requests and money transfers',
      'questions': [
        'Does someone ask for your UPI PIN or OTP?',
        'Are you being pressured to make a quick payment?',
        'Are you asked to scan an unexpected QR code?',
        'Does the recipient or payment request look unfamiliar?',
        'Have you independently verified the recipient?',
      ],
    },
    {
      'icon': Icons.work_outline,
      'title': 'Job / Investment Offer',
      'subtitle': 'Financial opportunities and employment',
      'questions': [
        'Does the offer ask you to pay money first?',
        'Does it promise guaranteed or unusually high returns?',
        'Are you being pressured to act immediately?',
        'Are you being asked for unnecessary banking or KYC information?',
        'Have you independently verified the company or opportunity?',
      ],
    },
    {
      'icon': Icons.people_outline,
      'title': 'Social Media',
      'subtitle': 'Fake profiles and account scams',
      'questions': [
        'Does the account ask for an OTP, password, or sensitive information?',
        'Does it ask for money unexpectedly?',
        'Is the account using pressure, fear, or an emotional story?',
        'Does the profile appear suspicious or impersonate someone?',
        'Have you independently verified the person?',
      ],
    },
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Scam Check',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        backgroundColor: Colors.white,
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.fromLTRB(20, 20, 20, 30),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(21),
              decoration: BoxDecoration(
                color: const Color(0xFFEAF3FF),
                borderRadius: BorderRadius.circular(22),
              ),
              child: const Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Icon(
                    Icons.shield_outlined,
                    color: Color(0xFF1565C0),
                    size: 34,
                  ),
                  SizedBox(height: 13),
                  Text(
                    'What are you checking?',
                    style: TextStyle(
                      fontSize: 22,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  SizedBox(height: 7),
                  Text(
                    'Choose the type of message, call, offer, or payment you are unsure about.',
                    style: TextStyle(
                      fontSize: 14,
                      height: 1.5,
                      color: Color(0xFF4B5563),
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 24),

            ...scamTypes.map(
              (type) => Padding(
                padding: const EdgeInsets.only(bottom: 13),
                child: _ScamTypeCard(
                  icon: type['icon'],
                  title: type['title'],
                  subtitle: type['subtitle'],
                  onTap: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => ScamQuestionsScreen(
                          title: type['title'],
                          questions: List<String>.from(type['questions']),
                        ),
                      ),
                    );
                  },
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class _ScamTypeCard extends StatelessWidget {
  final IconData icon;
  final String title;
  final String subtitle;
  final VoidCallback onTap;

  const _ScamTypeCard({
    required this.icon,
    required this.title,
    required this.subtitle,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return Material(
      color: Colors.white,
      borderRadius: BorderRadius.circular(20),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(20),
        child: Container(
          padding: const EdgeInsets.all(17),
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(20),
            border: Border.all(
              color: const Color(0xFFE2E8F0),
            ),
          ),
          child: Row(
            children: [
              Container(
                width: 54,
                height: 54,
                decoration: BoxDecoration(
                  color: const Color(0xFFEAF3FF),
                  borderRadius: BorderRadius.circular(16),
                ),
                child: Icon(
                  icon,
                  color: const Color(0xFF1565C0),
                  size: 27,
                ),
              ),
              const SizedBox(width: 15),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      title,
                      style: const TextStyle(
                        fontWeight: FontWeight.bold,
                        fontSize: 16,
                      ),
                    ),
                    const SizedBox(height: 5),
                    Text(
                      subtitle,
                      style: TextStyle(
                        color: Colors.grey.shade600,
                        fontSize: 13,
                      ),
                    ),
                  ],
                ),
              ),
              const Icon(
                Icons.arrow_forward_ios_rounded,
                size: 16,
                color: Colors.grey,
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// ============================================================
// SCAM QUESTIONS
// ============================================================

class ScamQuestionsScreen extends StatefulWidget {
  final String title;
  final List<String> questions;

  const ScamQuestionsScreen({
    super.key,
    required this.title,
    required this.questions,
  });

  @override
  State<ScamQuestionsScreen> createState() => _ScamQuestionsScreenState();
}

class _ScamQuestionsScreenState extends State<ScamQuestionsScreen> {
  int currentQuestion = 0;
  int score = 0;

  void answer(bool yes) {
    int points = 0;

    if (currentQuestion < 4 && yes) {
      points = 1;
    }

    if (currentQuestion == 4 && !yes) {
      points = 1;
    }

    final newScore = score + points;

    if (currentQuestion == widget.questions.length - 1) {
      Navigator.pushReplacement(
        context,
        MaterialPageRoute(
          builder: (context) => RiskResultScreen(
            title: widget.title,
            score: newScore,
          ),
        ),
      );
    } else {
      setState(() {
        score = newScore;
        currentQuestion++;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    final progress =
        (currentQuestion + 1) / widget.questions.length;

    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Scam Check',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        backgroundColor: Colors.white,
      ),
      body: Padding(
        padding: const EdgeInsets.fromLTRB(20, 20, 20, 30),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              widget.title,
              style: const TextStyle(
                fontSize: 23,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 14),

            ClipRRect(
              borderRadius: BorderRadius.circular(10),
              child: LinearProgressIndicator(
                value: progress,
                minHeight: 8,
                backgroundColor: const Color(0xFFE1E8F0),
                color: const Color(0xFF1565C0),
              ),
            ),

            const SizedBox(height: 10),

            Text(
              'Question ${currentQuestion + 1} of ${widget.questions.length}',
              style: TextStyle(
                fontSize: 13,
                color: Colors.grey.shade600,
              ),
            ),

            const SizedBox(height: 25),

            Expanded(
              child: _InteractiveQuestionCard(
                question: widget.questions[currentQuestion],
                onYes: () => answer(true),
                onNo: () => answer(false),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class _InteractiveQuestionCard extends StatelessWidget {
  final String question;
  final VoidCallback onYes;
  final VoidCallback onNo;

  const _InteractiveQuestionCard({
    required this.question,
    required this.onYes,
    required this.onNo,
  });

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Container(
          width: double.infinity,
          padding: const EdgeInsets.all(23),
          decoration: BoxDecoration(
            color: Colors.white,
            borderRadius: BorderRadius.circular(24),
            border: Border.all(
              color: const Color(0xFFE2E8F0),
            ),
          ),
          child: Column(
            children: [
              Container(
                width: 60,
                height: 60,
                decoration: BoxDecoration(
                  color: const Color(0xFFEAF3FF),
                  borderRadius: BorderRadius.circular(20),
                ),
                child: const Icon(
                  Icons.help_outline_rounded,
                  color: Color(0xFF1565C0),
                  size: 32,
                ),
              ),
              const SizedBox(height: 22),
              Text(
                question,
                textAlign: TextAlign.center,
                style: const TextStyle(
                  fontSize: 19,
                  height: 1.45,
                  fontWeight: FontWeight.w600,
                ),
              ),
            ],
          ),
        ),

        const Spacer(),

        Row(
          children: [
            Expanded(
              child: _AnswerButton(
                label: 'YES',
                icon: Icons.check_rounded,
                color: const Color(0xFFC62828),
                onTap: onYes,
              ),
            ),
            const SizedBox(width: 14),
            Expanded(
              child: _AnswerButton(
                label: 'NO',
                icon: Icons.close_rounded,
                color: const Color(0xFF2E7D32),
                onTap: onNo,
              ),
            ),
          ],
        ),
      ],
    );
  }
}

class _AnswerButton extends StatelessWidget {
  final String label;
  final IconData icon;
  final Color color;
  final VoidCallback onTap;

  const _AnswerButton({
    required this.label,
    required this.icon,
    required this.color,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton.icon(
      onPressed: onTap,
      icon: Icon(icon),
      label: Text(
        label,
        style: const TextStyle(
          fontWeight: FontWeight.bold,
          fontSize: 16,
        ),
      ),
      style: ElevatedButton.styleFrom(
        backgroundColor: color,
        foregroundColor: Colors.white,
        minimumSize: const Size.fromHeight(56),
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(17),
        ),
      ),
    );
  }
}

// ============================================================
// RISK RESULT
// ============================================================

class RiskResultScreen extends StatelessWidget {
  final String title;
  final int score;

  const RiskResultScreen({
    super.key,
    required this.title,
    required this.score,
  });

  @override
  Widget build(BuildContext context) {
    String riskTitle;
    String description;
    Color riskColor;
    IconData riskIcon;

    if (score <= 1) {
      riskTitle = 'Low Risk';
      description =
          'The situation does not show many common scam warning signs. '
          'Still, continue to verify important requests independently.';
      riskColor = const Color(0xFF2E7D32);
      riskIcon = Icons.check_circle_outline_rounded;
    } else if (score <= 3) {
      riskTitle = 'Suspicious';
      description =
          'There are some warning signs. Do not share sensitive information '
          'or make payments until you independently verify the situation.';
      riskColor = const Color(0xFFEF6C00);
      riskIcon = Icons.warning_amber_rounded;
    } else {
      riskTitle = 'High Risk';
      description =
          'Several strong warning signs are present. Stop the interaction '
          'and do not share information, install software, or transfer money.';
      riskColor = const Color(0xFFC62828);
      riskIcon = Icons.dangerous_outlined;
    }

    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Risk Result',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        backgroundColor: Colors.white,
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(20),
        child: Column(
          children: [
            const SizedBox(height: 25),

            Container(
              width: 110,
              height: 110,
              decoration: BoxDecoration(
                color: riskColor.withOpacity(0.10),
                shape: BoxShape.circle,
              ),
              child: Icon(
                riskIcon,
                color: riskColor,
                size: 62,
              ),
            ),

            const SizedBox(height: 22),

            Text(
              riskTitle,
              style: TextStyle(
                fontSize: 30,
                fontWeight: FontWeight.bold,
                color: riskColor,
              ),
            ),

            const SizedBox(height: 8),

            Text(
              title,
              style: TextStyle(
                fontSize: 15,
                color: Colors.grey.shade600,
              ),
            ),

            const SizedBox(height: 25),

            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(22),
              decoration: BoxDecoration(
                color: Colors.white,
                borderRadius: BorderRadius.circular(22),
                border: Border.all(
                  color: const Color(0xFFE2E8F0),
                ),
              ),
              child: Column(
                children: [
                  const Text(
                    'Risk Score',
                    style: TextStyle(
                      fontSize: 15,
                      color: Colors.grey,
                    ),
                  ),
                  const SizedBox(height: 5),
                  Text(
                    '$score / 5',
                    style: TextStyle(
                      fontSize: 34,
                      fontWeight: FontWeight.bold,
                      color: riskColor,
                    ),
                  ),
                  const SizedBox(height: 15),
                  Text(
                    description,
                    textAlign: TextAlign.center,
                    style: TextStyle(
                      fontSize: 14,
                      height: 1.5,
                      color: Colors.grey.shade700,
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 20),

            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(20),
              decoration: BoxDecoration(
                color: const Color(0xFFEAF3FF),
                borderRadius: BorderRadius.circular(20),
              ),
              child: const Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    'What should you do?',
                    style: TextStyle(
                      fontSize: 18,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  SizedBox(height: 13),
                  _SafetyTip(
                    text: 'Do not share OTPs, PINs, passwords, or sensitive information.',
                  ),
                  _SafetyTip(
                    text: 'Do not make a payment because someone is pressuring you.',
                  ),
                  _SafetyTip(
                    text: 'Verify the person, company, website, or payment independently.',
                  ),
                  _SafetyTip(
                    text: 'When something feels wrong, stop and take time to check.',
                  ),
                ],
              ),
            ),

            const SizedBox(height: 25),

            SizedBox(
              width: double.infinity,
              child: ElevatedButton(
                onPressed: () {
                  Navigator.popUntil(
                    context,
                    (route) => route.isFirst,
                  );
                },
                style: ElevatedButton.styleFrom(
                  backgroundColor: const Color(0xFF1565C0),
                  foregroundColor: Colors.white,
                  minimumSize: const Size.fromHeight(56),
                  shape: RoundedRectangleBorder(
                    borderRadius: BorderRadius.circular(17),
                  ),
                ),
                child: const Text(
                  'Back to Home',
                  style: TextStyle(
                    fontSize: 16,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class _SafetyTip extends StatelessWidget {
  final String text;

  const _SafetyTip({
    required this.text,
  });

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(bottom: 10),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          const Icon(
            Icons.check_circle_rounded,
            color: Color(0xFF1565C0),
            size: 19,
          ),
          const SizedBox(width: 9),
          Expanded(
            child: Text(
              text,
              style: const TextStyle(
                fontSize: 13,
                height: 1.45,
              ),
            ),
          ),
        ],
      ),
    );
  }
}
