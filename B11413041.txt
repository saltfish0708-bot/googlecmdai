# 需 pip install google-genai
from google import genai

api_key = open("GEMINI_API_KEY.txt").read().strip()

client = genai.Client(api_key=api_key)

print("*------------------------------------------*")
print("* Gemini AI                                *")
print("* 自由提問，按x，則離開                    *")
print("*                健行資工張妍妤          *")
print("*------------------------------------------*")
while True:
    I = input("問題請說: ")
    if I == 'x': break
    stream = client.models.generate_content_stream(
        model="gemini-2.5-flash",
        contents = I
    )

    for i in stream:
        print(i.text, end="", flush=True)
    print()
