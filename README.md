# list_methods.py using different colors I will demonstrate how the different list methods work

colors = ['orange', 'red', 'green']

# first I will sort the colors, followed by a copy to see the new arrangement 

colors.sort
colors.copy
  output ['green', 'orange', 'red']

# I will then add a needed color using the append method. this will add a new color at the end of the list 

colors.append('blue')

# Next I will insert the final needed number. the insert method allows me to pick where I place the number

colors.insert(2, 'white')

# My next step will be using the pop method to delete an item. pop will return the deleted value for view 

colors.pop(0)
  output 'green'

# The next step will delete the final unwanted piece, and the copy funtion will show the output 

colors.remove('orange')
colors.copy()
  output ['red','white','blue']

# In the final step I will clear the whole list, and using copy the output would come back as square brackets 

colors.clear()
colors.copy()
  output []




