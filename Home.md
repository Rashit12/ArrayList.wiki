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

3.Метод contains() - Метод для проверки наличия обьекта в массиве, который возвращает результат в виде boolean — true или false.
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



# Что такое java collection? Для чего он нужен и чем он лучше массивов

# Аналог for

