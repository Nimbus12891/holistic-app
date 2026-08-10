# holistic-app
fitness, nutrition, recovery, weight loss, etc
import time
import sys

def typewriter_print(text, delay=0.03):
    """Adds a terminal 'vibe' by printing text character by character."""
    for char in text:
        sys.stdout.write(char)
        sys.stdout.flush()
        time.sleep(delay)
    print()

def clear_screen():
    print("\n" * 50)

def display_header():
    clear_screen()
    print("======================================================")
    print(" 🌿 THE HOLISTIC ALCHEMIST : FITNESS & NUTRITION ⚽ ")
    print("======================================================")
    print("     Optimize the body. Nourish the mind.             \n")

def athletic_conditioning_module():
    print("\n--- 🏃 ATHLETIC CONDITIONING & MOBILITY ---")
    print("Select your training focus for today:")
    print("1. Pitch-Ready HIIT (Cardio & Agility)")
    print("2. Kinesiology-Based Core & Stability")
    print("3. Active Recovery & Dynamic Stretching")
    
    choice = input("Enter 1, 2, or 3: ")
    
    print("\nLoading session...")
    time.sleep(1)
    
    if choice == '1':
        typewriter_print("Executing Pitch-Ready HIIT...")
        typewriter_print("- 5 min: Dynamic warm-up (high knees, open the gate)")
        typewriter_print("- 15 min: Sprint intervals (30s on, 30s off)")
        typewriter_print("- 10 min: Multi-directional agility ladder drills")
    elif choice == '2':
        typewriter_print("Executing Core & Stability...")
        typewriter_print("- 3x12: Paloff presses")
        typewriter_print("- 3x15: Medicine ball rotational throws")
        typewriter_print("- 3x60s: Forearm planks with weight shifts")
    else:
        typewriter_print("Executing Active Recovery...")
        typewriter_print("- 10 min: Foam rolling (IT band, quads, calves)")
        typewriter_print("- 10 min: PNF stretching sequences")
        
    input("\nPress Enter to return to the main menu...")

def holistic_nutrition_module():
    print("\n--- 🥗 HOLISTIC WEIGHT LOSS MEAL PLAN ---")
    typewriter_print("Caloric Deficit Protocol + Natural Herbal Support\n")
    
    typewriter_print("🌅 MORNING:")
    typewriter_print("- Hydration: Warm Saffron water to support digestion.")
    typewriter_print("- Fuel: 3 hard-boiled eggs and a bowl of steel-cut oats.")
    
    typewriter_print("\n☀️ MIDDAY:")
    typewriter_print("- Fuel: Grilled chicken breast with a fresh basil and oregano salad.")
    typewriter_print("- Support: Cold-pressed green juice (kale, cucumber, ginger).")
    
    typewriter_print("\n🌙 EVENING:")
    typewriter_print("- Fuel: Baked white fish with roasted asparagus and sweet potato.")
    typewriter_print("- Support: Dragon's Blood tea or Rose Petal infusion for cellular recovery.")
    
    typewriter_print("\n🍨 CRAVING CRUSHER:")
    typewriter_print("- High-protein, low-calorie spun fruit sorbet (perfect for a Creami).")
    
    input("\nPress Enter to return to the main menu...")

def recovery_apothecary_module():
    print("\n--- 🧪 RECOVERY APOTHECARY ---")
    typewriter_print("Topical & herbal protocols for athletic recovery.")
    typewriter_print("\nPost-Match / Post-Workout Wash:")
    typewriter_print("- Custom 3-in-1 formulation: Vegetable glycerin, pure Castile soap, and peppermint essential oil to reduce inflammation.")
    typewriter_print("\nJoint & Muscle Salve:")
    typewriter_print("- Arnica and calendula infused balm applied directly to fatigued muscle groups.")
    
    input("\nPress Enter to return to the main menu...")

def main():
    while True:
        display_header()
        print("MAIN MENU:")
        print("[1] Athletic Conditioning")
        print("[2] Holistic Meal Plans (Weight Loss)")
        print("[3] Recovery Apothecary")
        print("[4] Exit Terminal")
        
        choice = input("\nExecute command (1-4): ")
        
        if choice == '1':
            athletic_conditioning_module()
        elif choice == '2':
            holistic_nutrition_module()
        elif choice == '3':
            recovery_apothecary_module()
        elif choice == '4':
            typewriter_print("\nShutting down terminal. Stay consistent. 🌿")
            break
        else:
            print("Invalid input. Please recalibrate and try again.")
            time.sleep(1.5)

if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\n\nEmergency override activated. Exiting terminal.")
        sys.exit()
