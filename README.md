import random

def guessing_game():
    """لعبة تخمين الأرقام"""
    number = random.randint(1, 100)
    attempts = 0
    guessed = False
    
    print("🎮 مرحبًا بك في لعبة التخمين!")
    print("فكرت في رقم بين 1 و 100")
    print("حاول تخمين الرقم...")
    print("-" * 40)
    
    while not guessed:
        try:
            guess = int(input("\n🤔 أدخل تخمينك: "))
            attempts += 1
            
            if guess < 1 or guess > 100:
                print("❌ الرقم يجب أن يكون بين 1 و 100")
                continue
            
            if guess < number:
                print(f"📈 الرقم الذي فكرت فيه أكبر من {guess}")
            elif guess > number:
                print(f"📉 الرقم الذي فكرت فيه أصغر من {guess}")
            else:
                print(f"\n🎉 ممتاز! خمنت الرقم بشكل صحيح!")
                print(f"📊 استغرقت {attempts} محاولة")
                guessed = True
                
        except ValueError:
            print("❌ أدخل رقم صحيح من فضلك")
    
    play_again = input("\nهل تريد اللعب مرة أخرى؟ (نعم/لا): ").lower()
    if play_again in ['نعم', 'yes', 'y']:
        guessing_game()
    else:
        print("شكرًا على اللعب! 👋")

if __name__ == "__main__":
    guessing_game()# M
