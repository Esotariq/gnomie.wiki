```

# -*- coding: utf-8 -*-
"""
Created on Thu Apr 20 17:35:44 2017

@author: tkhan
"""
import numpy as np
M = np.zeros((8,8))
FUNCTIONS = ['Ni', 'Ne', 'Si', 'Se', 'Fi', 'Fe', 'Ti', 'Te']
def main():
    for i in np.arange(30):
        hello()
    
    M = M/np.matmul(np.ones((8,1)), np.sum(M,1).reshape((1,8))).T
    E = np.linalg.eig(M)
    V = E[1][:,(E[0]>0.9999) & (E[0] < 1.00001)]
    V = np.real(V/sum(V))
    printCogFunctions(V)
    return E
def printCogFunctions(V):
    ordr = np.argsort(-V,0).reshape((8,))
    if (ordr[0] < 4):
        print('The first function is %s' % FUNCTIONS[ordr[0]])
        if FUNCTIONS[ordr[0]][1]=='i':        
            for j in np.arange(1,len(ordr)):            
                if ordr[j]<4:
                    continue
                if FUNCTIONS[ordr[j]][1]=='e':          
                    print('The second function is %s' % FUNCTIONS[ordr[j]])
                    break
def hello():
    """Return a friendly HTTP greeting."""

    #'If you could only do one would you'
    #'conceptualize ideas or implement ideas
    Ni_verbs = ['conceptualize', 'envision', 'day-dream', 'research', 'theorize',
                'hypothesize', 'predict', 'anticipate', 'perspective-shift']
    Ni_nouns = ['ideas', 'theories', 'models', 'analogies', 'frameworks', 'the future']
    
    Si_verbs = ['memorize and savor', 're-live your favorite', 'immerse yourself in' ]
    Si_nouns = ['events', 'past experiences', 'traditions', 'history', 'the past']
    
    Te_verbs = ['implement', 'plan', 'organize', 'co-ordinate', 'sequence', 
                'prioritize', 'schedule', 'systematize'] 
    Te_nouns = ['resources', 'ideas', 'Actons', 'Events', 'things', 
    'machines', 'systems']            
    
    Fe_verbs = ['affirm', 'harmonize', 'organize', 'co-ordinate', 'empathize with', 
                'be considerate of', 'connect to', 'Unify', 'galvanize', 'accomodate the needs of' ]
    Fe_nouns = ['people', 'others', 'groups', 'communities', 'cultures'] # social norms
    
    Ti_verbs = ['categorize', 'classify', 'check consistency', 'analyze', 
                'notice discrepancy', 'cleans', 'itemize']
    Ti_nouns = ['explanations', 'systems', 'things', 'facts'] 
    
    Fi_verbs = ['reconcile your own', 'stand up for your', 'be true to your', 
                'notice contradicting']
    Fi_nouns = ['personal feelings', 'personal values', 'personal principles', 'life narratives'] 
    
    Se_verbs = ['experience', 'respond to', 'adapt to', 'observe']
    Se_nouns = ['actions', 'dynamic environments', 'events', 'the present']    
    
    Ne_verbs = ['connect', 'brainstorm', 'foresee', 'pattern-recognize', 
                'play with', 'explore'] 
    Ne_nouns = ['new ideas', 'new possibilities', 'meanings']
    
    Verbs = [Ni_verbs, Ne_verbs, Si_verbs, Se_verbs, Fi_verbs, Fe_verbs, 
     Ti_verbs, Te_verbs]
    Nouns = [Ni_nouns, Ne_nouns, Si_nouns, Se_nouns, Fi_nouns, Fe_nouns,
     Ti_nouns, Te_nouns]
    
    QUESTIONS = [
    'I prefer to']
    
        
    k1 = np.random.randint(0,8)
    verbs = Verbs[k1]
    nouns = Nouns[k1]
    # Select a random verb and a random noun
    verb1 = verbs[np.random.randint(0,len(verbs))]
    noun1 = nouns[np.random.randint(0,len(nouns))]
    
    indexes = np.arange(8)
    indexes = indexes[~(indexes == k1)]
    k2 = indexes[np.random.randint(0,7)]
    
    verbs = Verbs[k2]
    nouns = Nouns[k2]
    
    verb2 = verbs[np.random.randint(0,len(verbs))]
    noun2 = nouns[np.random.randint(0,len(nouns))]
    q = np.random.randint(0,len(QUESTIONS));
    question = QUESTIONS[q]
    
    result = input('%s %s %s OR %s %s?' % (question, verb1, noun1, verb2, noun2))
    result = int(result)
    if q < 0:
        result = 11 - result
    M[k1,k1] = M[k1,k1] + int(result>=5) + result/10.0
    M[k2,k1] = M[k2,k1] + int(result>=5) + result/10.0
    M[k2,k2] = M[k2,k2] + int(result<=5) + (11.0 - result)/10.0
    M[k1,k2] = M[k1,k2] + int(result<=5) + (11.0 - result)/10.0
    
```