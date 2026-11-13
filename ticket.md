# Proration przy zmianie liczby miejsc lub planu taryfowego

## Zgłoszenie

Zaimplementuj proration przy zmianie liczby miejsc lub planu taryfowego w trakcie
bieżącego cyklu rozliczeniowego (BillingService):

1. naliczanie dzienne, zarówno dla planów miesięcznych, jak i rocznych
2. podwyższenie (miejsc lub planu) jest pobierane od razu, proporcjonalnie za pozostałą część okresu
3. obniżenie jest zaliczane jako kredyt na następną fakturę i nie jest zwracane od razu
4. aktywny rabat lub kod promocyjny obowiązuje także dla kwoty po proration
5. przejście z planu rocznego na miesięczny w trakcie cyklu jest zabronione, możliwe tylko w dniu odnowienia subskrypcji
6. miejsca dodane w trakcie 14-dniowego okresu próbnego nie są płatne
7. zaokrąglanie kwoty końcowej: half up do centa, bez zaokrąglania bankierskiego
