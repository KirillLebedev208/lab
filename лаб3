import time
import random
class MooreMashine:
    def __init__(self):
        self.state = "patrol"
        self.outputs = {
            "patrol":"Следит за окружением",
            "chase":"Преследует игрока",
            "attack":"атакует игрока",
        }
        self.transitions = {
            ("patrol", "see_player"):"chase",
            ("patrol", "lost_player"):"patrol",
            ("chase", "lost_player"):"patrol",
            ("chase", "see_player"):"chase",
            ("chase", "distance_shorted"):"attack",
            ("attack","lost_player"):"chase",
            ("attack","see_player"):"attack",
            ("attack","distance_shorted"):"attack",
        }
    def get_output(self):
        return self.outputs[self.state]
    def process(self, event):
        key = (self.state, event)
        if key in self.transitions:
            self.state = self.transitions[key]
        return self.get_output()
class MealyMashine:
    def __init__(self):
        self.state = "patrol"
        self.transitions = {
            ("patrol", "see_player"):("chase","заметил игрока"),
            ("patrol", "lost_player"):("patrol","продолжает патруль"),
            ("chase", "lost_player"):("patrol","возращается к патрулю"),
            ("chase", "see_player"):("chase","преследует игрока"),
            ("chase", "distance_shorted"):("attack", "начинает атаку"),
            ("attack", "lost_player"):("chase", "преследует игрока"),
            ("attack", "see_player"):("attack", "атакует игрока"),
            ("attack", "distance_shorted"):("attack", "атакует игрока"),
        }
    def process(self, event):
        key = (self.state, event)
        if key in self.transitions:
            new_state, output = self.transitions[key]
            self.state = new_state
            return output
        return "нет действия"
def marcov_increment(binary_str):
    s = binary_str + 'a'
    rules = [
        ("1a","a0"),
        ("0a","1"),
        ("a","1"),
    ]
    steps = 0
    while True:
        applied = False
        for lhs, rhs in rules:
            if lhs in s:
                s=s.replace(lhs, rhs, 1)
                applied = True
                steps+=1
                print(f"шаг:{steps}: {lhs}->{rhs} |{s}")
                break
        if not applied:
            break
    return s
if __name__ == "__main__":
    N =10_000
    events = [random.choice(["see_player", "lost_player", "distance_shorted"]) for _ in range(N)]
    moore = MooreMashine()
    start = time.perf_counter()
    for event in events:
        moore.process(event)
    time_moore = time.perf_counter() - start
    mealy = MealyMashine()
    start = time.perf_counter()
    for event in events:
        mealy.process(event)
    time_mealy = time.perf_counter() - start
    print(f"Событий:{N}")
    print(f"Мура:{time_moore:.6f}сек")
    print(f"Мили:{time_mealy:.6f}сек")
    print(f"Быстрее:{'Мили' if time_mealy < time_moore else 'Мура'}")
    a = input("введите двоичное число: ")
    print("Результат", marcov_increment(a))
