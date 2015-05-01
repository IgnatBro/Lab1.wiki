Welcome to the Lab1 wiki!
void __fastcall TForm1::Button1Click(TObject *Sender)
{
if (Edit1->Text=="" && Edit2->Text=="") //Проверяем введены ли числа
{
ShowMessage ("Числа не введены!"); // Если нет ты выводим сообщение
}
else //Если введены то
{
float a; // Переменная для числа a
float b; // Переменная для числа b
float result; // Переменная для результата
a=StrToFloat (Edit1->Text); // Берем из первого эдита строку и переводим ее в число
b=StrToFloat (Edit2->Text); // Берем из первого эдита строку и переводим ее в число
result=a+b; // Складываем два числа и помещаем в переменную для результата
Edit3->Text=FloatToStr (result); // Выводим значение переменной результат
}
}