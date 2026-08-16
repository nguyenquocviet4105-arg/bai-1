# bai-1
sự khởi đầu 
import pyttsx3
import datetime 
import webbrowser as wb
import speech_recognition as sr
friday=pyttsx3.init ()
voice= friday.getProperty('voices')
friday.setProperty('voice',voice [1].id )
def speak (audio):
    print ('Nguyễn Quốc Việt'+ audio)
    friday .say (audio)
    friday .runAndWait()
def time ():
    Time=datetime.datetime.now().strftime("%I:%M: %p")
    speak (Time)
def welcome ():
    hour =  datetime.datetime.now().hour
    if  hour >=6 and hour <12:
        speak (" chao buoi sang")
    elif hour >=12 and hour <18:
        speak (" chao buoi chieu ")
    if hour >=18 and hour <24 :
        speak (" chao buoi toi ")
    else :
        speak ("  sorry  ")
    speak (" How can i hepl you")
def command  ():
    c = sr.Recognizer()
    with sr.Microphone() as source:
        c.pause_threshold = 2
        audio = c.listen(source)
    try :
        puery = c.recognize_google (audio ,language= 'en ')
        print ("viet ido :",query)
    except sr .UnkunownaValueError :
        print ("bo khong hieu")
        query =  str (input ("nhap cua lenh : "))
if __name__ == "__main__":
    welcome ()
    while True :
        qury = command ().lower ()
        if "google "in query :
            speak ("what shold I search boss ?")
            search = command () .lower ()
            url = f"https://www.google.com/?hl=vi/ seaech?q=(search)"
            wb.get().open(url)
            speak (f"here is your {search} on google" )
            
