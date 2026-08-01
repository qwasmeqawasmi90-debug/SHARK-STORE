--[[

(يَا أَيُّهَا الَّذِينَ آمَنُوا كُلُوا مِن طَيِّبَاتِ مَا رَزَقْنَاكُمْ وَاشْكُرُوا لِلَّـهِ إِن كُنتُمْ إِيَّاهُ تَعْبُدُونَ)

(هُوَ الَّذِي يُرِيكُمْ آيَاتِهِ وَيُنَزِّلُ لَكُم مِّنَ السَّمَاءِ رِزْقًا وَمَا يَتَذَكَّرُ إِلَّا مَن يُنِيبُ)

DISCORD : https://discord.gg/FQjjZk6wXV

███████╗███████╗    ███████╗████████╗ ██████╗ ██████╗ ███████╗
██╔════╝██╔════╝    ██╔════╝╚══██╔══╝██╔═══██╗██╔══██╗██╔════╝
███████╗█████╗      ███████╗   ██║   ██║   ██║██████╔╝█████╗  
╚════██║██╔══╝      ╚════██║   ██║   ██║   ██║██╔══██╗██╔══╝  
███████║███████╗    ███████║   ██║   ╚██████╔╝██║  ██║███████╗
╚══════╝╚══════╝    ╚══════╝   ╚═╝    ╚═════╝ ╚═╝  ╚═╝╚══════╝                                                                                                                                                                                             
                                                                           
]]--

local cfg = {}
cfg.rent_factor = 0.50
cfg.sell_factor = 0.25
cfg.garage_types = {

  ["BT-Audi"] = { 
    _config = {vtype="car",blipid=357,blipcolor=77},

  ["BT-AudiR1"] = {"2021 Audi RS7", 0, "<img class='CarImg' src='https://i.ibb.co/Cpdg3mF7/BT-AudiR1.png' width='100' height='50' >"},
  ["BT-AudiR2"] = {"Audi S3 2015", 0, "<img class='CarImg' src='https://i.ibb.co/vxC83SMy/BT-AudiR2.png' width='100' height='50' >"},
  ["BT-AudiR3"] = {"Audi RSQ8 2022", 0, "<img class='CarImg' src='https://i.ibb.co/zTQBsvqh/BT-AudiR3.png' width='100' height='50' >"},
  ["BT-AudiR4"] = {"2023 Audi Q5", 0, "<img class='CarImg' src='https://i.ibb.co/WNqyFC8w/BT-AudiR4.png' width='100' height='50' >"},
  ["BT-AudiR5"] = {"2015 Audi R8 Coupé", 0, "<img class='CarImg' src='https://i.ibb.co/FkwfZRpd/BT-AudiR5.png' width='100' height='50' >"},
  ["BT-AudiR6"] = {"2023 Audi Q6 50 TFSI", 0, "<img class='CarImg' src='https://i.ibb.co/CsvgBzx9/BT-AudiR6.png' width='100' height='50' >"},
  ["BT-AudiR7"] = {"Audi RS 3 Sportbac 2021", 0, "<img class='CarImg' src='https://i.ibb.co/ZzJftXDJ/BT-AudiR7.png' width='100' height='50' >"},
  ["BT-AudiR8"] = {"2018 Audi RS5 Coupe", 0, "<img class='CarImg' src='https://i.ibb.co/p6MvXgYH/BT-AudiR8.png' width='100' height='50' >"},
  ["BT-AudiR9"] = {"Audi RS 5 Cabriolet 2022", 0, "<img class='CarImg' src='https://i.ibb.co/DDJtrbgP/BT-AudiR9.png' width='100' height='50' >"},
  ["BT-AudiR10"] = {"Audi TT Coupé", 0, "<img class='CarImg' src='https://i.ibb.co/Gf0fkq5Z/BT-AudiR10.png' width='100' height='50' >"},
},
    }

cfg.garages = {
}
return cfg

--[[

(يَا أَيُّهَا الَّذِينَ آمَنُوا كُلُوا مِن طَيِّبَاتِ مَا رَزَقْنَاكُمْ وَاشْكُرُوا لِلَّـهِ إِن كُنتُمْ إِيَّاهُ تَعْبُدُونَ)

(هُوَ الَّذِي يُرِيكُمْ آيَاتِهِ وَيُنَزِّلُ لَكُم مِّنَ السَّمَاءِ رِزْقًا وَمَا يَتَذَكَّرُ إِلَّا مَن يُنِيبُ)

DISCORD : https://discord.gg/FQjjZk6wXV

███████╗███████╗    ███████╗████████╗ ██████╗ ██████╗ ███████╗
██╔════╝██╔════╝    ██╔════╝╚══██╔══╝██╔═══██╗██╔══██╗██╔════╝
███████╗█████╗      ███████╗   ██║   ██║   ██║██████╔╝█████╗  
╚════██║██╔══╝      ╚════██║   ██║   ██║   ██║██╔══██╗██╔══╝  
███████║███████╗    ███████║   ██║   ╚██████╔╝██║  ██║███████╗
╚══════╝╚══════╝    ╚══════╝   ╚═╝    ╚═════╝ ╚═╝  ╚═╝╚══════╝                                                                                                                                                                                             
  
]]--
