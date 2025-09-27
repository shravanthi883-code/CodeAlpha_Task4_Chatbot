# CodeAlpha_Task4_Chatbot
# Task 4: Basic Chatbot

def chatbot():
    print("🤖 Chatbot is ready! Type 'bye' to exit.\n")
    
    while True:
        user_input = input("You: ").lower()

        if user_input == "hello":
            print("Chatbot: Hi!")
        elif user_input == "how are you":
            print("Chatbot: I'm fine, thanks!")
        elif user_input == "bye":
            print("Chatbot: Goodbye!")
            break
        else:
            print("Chatbot: I don't understand.")

# Run the chatbot
chatbot()
