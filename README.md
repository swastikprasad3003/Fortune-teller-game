    game= input("Have you played the game FORTUNE TELLER?🧐\nYES or NO\nEnter: ").lower()


    if(game=="yes"):
        print("Nice, Lets play again")

    elif(game=="no"):
        print("No problem, I'll tell you abut it and then we'll play")
        print("In childhood, you've seen some kids used to play with a paper\nThey just somehow fold the paper like we can fix it on           your four finger \ni.e. 2 thums and 2 index finger and ask for\nWhich colour which colour do you choose...\nIt's like that,            lets play")

    game2= input("Do you want to play\nOK or OK because there is no option for not playung the game 😁\nEnter: ").lower()

    if(game2=="ok"):
        print("Let's play")
        print("SO let's play\nI'm giving you 5 colours to choose: RED🔴, BLUE🔵, GREEN🟢, YELLOW🟡, ORANGE🟠")

        while True:

            a= input("Which colour which colour do you choose?🧐🧐: ").lower()

            if(a=="red"):    
                print("Bad Luck !!!!!\n₹100 fine to pay\nThis colour means (आ बैल मुझे मार 🐃🐃)")
            elif(a=="blue"):    
                print("Punishment!!!!!\nSince you've choosen this colour, you've to buy something special for me 😁😁")
            elif(a=="green"):    
                print("You have to wear green dress tomorrow 🙂")   
            elif(a=="yellow"):    
                print("Tomorrow worship Lord Shree Krishna")
            elif(a=="orange"):    
                print("Oranges give quick energy, sharpen memory, and boost immunity to prevent sick days.\nI'm just a great teacher😜")
            else:    
                print("You chose invalid colour\n Choose from the list")

            b = input("\nWant Round NEXT or LEAVE\nEnter: ").lower()
    
            if b == "leave":    
                print("Good Bye!")
                break 
        
            elif b == "next":
                print("Let's play another round! 🎮")
                continue

    elif("no"):
        print("If you dont want to play, just simply give Krish ₹500 as a fine...🚨\nType FINE PAID to end the game")
        q= input("Enter: ").lower()
    
        if(q!="fine paid"):
            print("SO let's play\nI'm giving you 5 colours to choose: RED🔴, BLUE🔵, GREEN🟢, YELLOW🟡, ORANGE🟠")

            while True:

                a= input("Which colour which colour do you choose?🧐🧐: ").lower()

                if(a=="red"):    
                    print("Bad Luck !!!!!\n₹100 fine to pay\nThis colour means (आ बैल मुझे मार 🐃🐃)")
                elif(a=="blue"):    
                    print("Punishment!!!!!\nSince you've choosen this colour, you've to buy something special for me 😁😁")
                elif(a=="green"):    
                    print("You have to wear green dress tomorrow 🙂")   
                elif(a=="yellow"):    
                    print("Tomorrow worship Lord Shree Krishna")
                elif(a=="orange"):    
                    print("Oranges give quick energy, sharpen memory, and boost immunity to prevent sick days.\nI'm just a great                                 teacher😜")
                else:    
                    print("You chose invalid colour\n Choose from the list")

                b = input("\nWant Round NEXT or LEAVE\nEnter: ").lower()
    
                if b == "leave":    
                    print("Good Bye!")
                    break 
        
                elif b == "next":
                    print("Let's play another round! 🎮")
                    continue

        elif(q=="fine paid"):
            print("Good Bye!")
