class Pheromones:
    dict = jakiś_szajs_w_stylu(Map<Pair<GameBoard, GameBoard>, Pheromone>)
    def check(self, timestamp, gb1, gb2):
        return self.get(gb1, gb2).get(timestamp)
    def get(self, gb1, gb2):
        p1 = self.dict[Pair(gb1, gb2)]
        p2 = self.dict[Pair(gb2, gb1)]
        if p1:
            return p1
        elif p2:
            return p2
        else:
            p = Pheromone(timestamp)
            dict[Pair(gb1, gb2)] = p
            return p

pheromones = Pheromones()
initial_state = GameBoard(SimpleGenerator.generate())
pheromone_for_ant = ileśtam

class mruffka:
    current_state = initial_state
    timestamp = 0
    memory = []
    def step(self):
        if check():
            return True
        steps = self.current_state.getPossibleTransitions()
        probabilites = jakiś_szajs_w_stylu(Map<GameBoard, Double>)
        for step in steps:
            probabilites[step] = pheromones.check(
                timestamp, self.current_state, step
            )
        memory.push(current_state)
        current_state = choose_with_probability(steps, probabilities)
        return False
    def check(self):
        return self.current_state.isFinished()
    def spread(self):
        i = 1
        while i < len(history):
            pheromones.get(history[i-1], history[i]).add(pheromone_for_ant/len(history))
            i += 1

def odpal_mrowke(ilosc)
    m = mruffka()
    while !m.step():
        pass
    return m

def odpal_mrowki(ilosc):
    #odpala ilosc razy odpal_mrowke
    #gdy wszystkie skoncza odpala na kazdej m.spread()
    #zwraca jakas mrowke, czy cos

ilosc_prob = ileśtam
ilosc_mrowek = ileśtam
def mrowkuj():
    i = 0
    while i < ilosc_prob:
        result = odpal_mrowki(ilosc_mrowek)
        i += 1
    return result