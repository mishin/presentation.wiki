### Использование Eclipse в качестве редактора Perl.
Плагины
 * [Bracketeer: the ultimate bracket plugin](https://mcuoneclipse.com/2012/06/10/bracketeer-the-ultimate-bracket-plugin/) - подсветка скобок, CTRL+SHIFT+P - прыжок на соседнюю скобку (в vim режиме, конечно, %)
 * [Vrapper (Vim)](https://marketplace.eclipse.org/content/vrapper-vim) - Эмуляция Vim, CTRL+SHIFT+I (переключение в этот режим)
 * [ObjectAid UML Explorer](http://marketplace.eclipse.org/content/objectaid-uml-explorer)
 * [EPIC - Perl Editor and IDE for Eclipse](http://www.epic-ide.org/)

* Отладка кода
* Установка условия при отладке.
* Изменения значения переменной.
* Патчи из git
* UML диаграммы
* Merge Tool: CTRL-. (next) and CTRL-, (previous)
* Переключение между ветками
* Настройка элементов меню
* Мои любимые клавиатурные комбинации

### Реализация паттерна «Наблюдатель» на Moose.
* Мэтт Вайсфельд "Объектно-ориентированное мышление". (фото книжки)
* Введение в UML
* Классы - чертеж объекта
* Интерфейсы - профессия
* Паттерны
* Low Coupling (Низкая связанность)
* High Cohesion (Высокая степень зацепления)
* Паттерн Observer (наблюдатель, издатель-подписчик)
* Эрик Фримен, Элизабет Фримен. Паттерны проектирования = Head First Desing Patterns. (фото книжки) 
* [Паттерны ООП в метафорах](https://habrahabr.ru/post/136766/)
* Код на Moose
* Код на Perl6


````java
// В примере описывается получение данных от метеорологической станции (класс WeatherData, рассылатель событий) и 
//использование их для вывода на экран (класс CurrentConditionsDisplay, слушатель событий). 
//Слушатель регистрируется у наблюдателя с помощью метода registerObserver (при этом слушатель заносится в список observers).
//Регистрация происходит в момент создания объекта currentDisplay, т.к. метод registerObserver применяется в конструкторе.  
//При изменении погодных данных вызывается метод notifyObservers, который в свою очередь вызывает метод update 
//у всех слушателей, передавая им обновлённые данные.
import java.util.ArrayList;
import java.util.List;

public class WeatherStation {
    public static void main(String[] args) {
        WeatherData weatherData = new WeatherData();

        CurrentConditionsDisplay currentDisplay = new CurrentConditionsDisplay(weatherData);
        weatherData.setMeasurements(29f, 65f, 745);
        weatherData.setMeasurements(39f, 70f, 760);
        weatherData.setMeasurements(42f, 72f, 763);
    }
}

interface Observer {
    void update (float temperature, float humidity, int pressure);
}

interface Observable {
    void registerObserver(Observer o);
    void removeObserver(Observer o);
    void notifyObservers();
}

class WeatherData implements Observable {
    private List<Observer> observers;
    private float temperature;
    private float humidity;
    private int pressure;
    
    public WeatherData() {
        observers = new ArrayList<Observer>();
    }
    
    @Override
    public void registerObserver(Observer o) {
        observers.add(o);
    }

    @Override
    public void removeObserver(Observer o) {
        observers.remove(o);
    }

    @Override
    public void notifyObservers() {
        for (Observer observer : observers)
            observer.update(temperature, humidity, pressure);
    }
         
    public void setMeasurements(float temperature, float humidity, int pressure) {
        this.temperature = temperature;
        this.humidity = humidity;
        this.pressure = pressure;
        notifyObservers();
    }
}

class CurrentConditionsDisplay implements Observer {
    private float temperature;
    private float humidity;
    private int pressure;
    private WeatherData weatherData;
    
    public CurrentConditionsDisplay(WeatherData weatherData) {
        this.weatherData = weatherData;
        weatherData.registerObserver(this);
    }
    
    @Override
    public void update(float temperature, float humidity, int pressure) {
        this.temperature = temperature;
        this.humidity = humidity;
        this.pressure = pressure;
        display();
    }

    public void display() {
        System.out.printf("Сейчас значения: %.1f градусов цельсия и %.1f %% влажности. Давление %d мм рт. ст.\n", temperature, humidity, pressure);
    }
}
````

https://github.com/markmontymark/patterns/tree/master/perl6/lib/Patterns/Behavioral/Observer

````perl
use Std;    #for signature and postfix deref

package Observable {
    use Moose;
    use Std;

    has 'observers' => ( is => 'rw', default => sub { [] } );

    #TODO: this can be delegated
    sub register_observer($self, $observer) {
        push $self->observers->@*, $observer;
    }

    sub notify_observers($self, @rest) {
        $_->notify(@rest) for $self->observers->@*;
    }
}

package Observer1 {
    use Moose;
    use Std;

    sub register($self, $observable) {
        $observable->register_observer($self);
    }

    sub notify {
        my $self    = shift;
        my $message = shift;
        say $message;
    }
}

package Observer2 {
    use Moose;
    use Std;

    sub register($self, $observable) {
        $observable->register_observer($self);
    }

    sub notify {
        my $self    = shift;
        my $message = shift;
        say $message;
    }
}

my $subject = Observable->new();

my $observer1 = Observer1->new->register($subject);
my $observer2 = Observer2->new->register($subject);

$subject->notify_observers('test');
````

http://blog.meihao.us/tech/2015/06/30/observer-pattern-in-perl.html
https://github.com/ynonp/perl-design-patterns/blob/master/observer/demo1.pl
https://github.com/ynonp/perl-design-patterns/blob/master/observer/demo1_starter.pl

http://www.slideshare.net/YnonPerek/moose-design-patterns