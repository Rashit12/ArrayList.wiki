Welcome to the ArrayList wiki!
# Что такое ArrayList?
ArrayList - это тот же массив, но с большими возможностями. Например, ArrayList является автоматически расширяемым.
# Методы предоставляющие ArrayList
1.Метод add() - метод для добавления нового элемента. Новый элемент добавляется в конец списка. Например:

public static void main(String[] args) {

   ArrayList Cars = new ArrayList();

   Cars.add(new Car("BMW"));

}

2.Метод indexOf() - метод для нахождения индекса объекта по ссылке на объект. Например:


public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");
 
   cats.add(tomas);
 
   int tomasIndex = cats.indexOf(tomas);

   System.out.println(tomasIndex);

}

3.Метод contains() - Метод для проверки наличия объекта в массиве, который возвращает результат в виде boolean — true или false.

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.remove(pushok);

   System.out.println(cats.contains(pushok));

}

4.Методы: add(int индекс, Cat Элемент) и set(int индекс, Cat Элемент) - позволяют вставлять данные не только в конец массива, но и в любую ячейку по индексу. Разница в том, что вставка через set() стирает старое значение, хранящееся в ячейке, а вставка через add() сначала сдвигает все элементы начиная с выбранного индекса к концу массива, а в образовавшуюся пустую ячейку добавляет нужный объект.

1)

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat jack = new Cat("Джек");

   Cat ella = new Cat("Элла");

   cats.add(thomas);

   cats.add(jack);

   cats.set(0, ella);

   System.out.println(cats.toString());

}


2)

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat jack = new Cat("Джек");

   Cat ella = new Cat("Элла");

   cats.add(thomas);

   cats.add(jack);

   cats.add(0, ella);

   System.out.println(cats.toString());

}


5.Метод clear() - используется чтобы полностью очистить список.

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat jack = new Cat("Джек");

   Cat ella = new Cat("Элла");

   Cat pushok = new Cat("Пушок");

   cats.add(thomas);

   cats.add(jack);

   cats.add(ella);

   cats.add(pushok);

   cats.clear();

   System.out.println(cats.toString());
}

6.Метод size() - метод для того, чтобы узнать размер массива.

public static void main(String[] args) {

   ArrayList<Cat> cats = new ArrayList<>();

   Cat thomas = new Cat("Томас");

   Cat jack = new Cat("Джек");

   cats.add(thomas);

   cats.add(jack);

   System.out.println(cats.size());
}



# Что такое java collection? Для чего он нужен и чем он лучше массивов?
Коллекция - объект способный хранить группу одинаковых элементов. Они лучше массивов тем, что они имеют более широкий функционал.

Java collection используется для:

1) Cортировки. При помощи метода sort():


public static void main(java.lang.String[] args) {

       String thomas = new String("Томас");

       String ella = new String("Элла");

       ArrayList<String> Cats = new ArrayList<>(Arrays.asList(ella, thomas));

       Collections.sort(Cats);

       System.out.println(Cats);
}

2)Нахождения минимального и максимального элемента. При помощи методов min() и max():

public static void main(java.lang.String[] args) {

   ArrayList<Integer> numbers = new ArrayList<>(Arrays.asList(2,8,1,4,3,5,6));

   System.out.println(Collections.min(numbers));

   System.out.println(Collections.max(numbers));

}

3)Для того, чтобы элементы шли в обратном порядке алфавита. При помощи метода sort().

public static void main(java.lang.String[] args) {

       String thomas = new String("Томас");

       String ella = new String("Элла");

       ArrayList<String> Cats = new ArrayList<>(Arrays.asList(ella, thomas));

       Collections.sort(Cats);

       Collections.reverse(Cats);

       System.out.println(Cats);
}

4)Реализации механизма работы лотереи. При помощи shuffle():

public static void main(java.lang.String[] args) {

       ArrayList<Integer> lottery = new ArrayList<>(100);
       for (int i = 1; i <= 100; i++) {

           lott.add(i);

       }

       Collections.shuffle(lottery);
       for (int i = 0; i < 10; i++) {

           System.out.println(lott.get(i));
       }

   }

5)Создания из переданного списка его неизменяемый вариант. В него нельзя будет ни добавить, ни удалить элемент. При помощи метода unmodifiableList():

public static void main(java.lang.String[] args) {

       String thomas = new String("Томас");

       String ella = new String("Элла");

      List<String> Cats = Collections.unmodifiableList(new ArrayList<>(Arrays.asList(ella, thomas)));

}

6)Исправления порядка элементов списке. При помощи метода swap():

public static void main(java.lang.String[] args) {

       String thomas = new String("Томас");

       String ella = new String("Элла");

       ArrayList<String> Cats = new ArrayList<>(Arrays.asList(thomas, ella));

       System.out.println(Cats);

       Collections.swap(Cats, Cats.indexOf(thomas), Cats.indexOf(ella));

       System.out.println(Cats);

}

7)Проверки повторения объектов коллекций

public static void main(java.lang.String[] args) {

       String thomas = new String("Томас");

       String ella = new String("Элла");

       String jack = new String("Джек");

       String pushok = new String("Пушок");

       ArrayList<String> Cats1 = new ArrayList<>(Arrays.asList(ella, thomas, jack));

       ArrayList<String> Cats2 = new ArrayList<>(Arrays.asList(pushok, jack));

       System.out.println(Collections.disjoint(Cats1, Cats2));

# Итератор
Итератор - это объект который позволяет перемещаться по элементам последовательности. Итераторы имеют одинаковый интерфейс: получение текущего элемента, перемещение к следующему.

Методы Iterator'а:

boolean hasNext() — если в объекте остались значение — метод вернет true, если значения кончились false.

E next() — возвращает следующий элемент коллекции.

void remove() — удалит элемент, который был в последний раз получен методом next().

# Аналог for - foreach
Конструкция foreach не требует ручного изменения переменной, цикл автоматически выполняет эту работу.

Пример с for:

int [] nums = {5, 2 ,3 ,6 ,1};
int sum = 0;
for (int i = 0; i < 5 ; i++) {
      sum = sum + nums[i];       
        } 
Тот же пример, но с foreach:

int [] nums = {5, 2 ,3 ,6 ,1};
int sum = 0;
for (int i : nums) {
      sum = sum + i;       
        } 



