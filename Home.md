<form asp-action="Create" method="post">

    <div class="container">
        <div class="validation" asp-validation-summary="All"></div>
        <div class="row">
            @* Лево *@
            <div class="col-md-8" style="font-size: 0.8em;">
                <div class="row">
                    <div class="col-md-1"></div>
                    <div class="col-md-10" style="height: 96px; border:4px double black; background-color: #dfdfdf ; text-align: center; vertical-align:top;">
                        ОБЩЕСТВО С ОГРАНИЧЕННОЙ ОТВЕТСТВЕННОСТЬЮ<br>«АКВАТЕХНИК»<br>№ RA.RU.312268<br>443058, г.САМАРА ул.ФИЗКУЛЬТУРНАЯ д.90, офис 1.007-1.008<br>Самара
                    </div>
                    <div class="col-md-1"></div>

                    <div class="col-md-12"><br></div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Протокол поверки </div>
                    <div class="col-md-5" style="text-align: left;"><label >@Model.Num_Protokol</label></div>
                        @* 163-@UserManager.Users.FirstOrDefault().LastName - ID за сутки *@
                    <div class="col-md-1"></div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Дата </div>
                    <div class="col-md-5" style="text-align: left;"><input type="date" asp-for="Date" id="dateInput" /></div>
                    <div class="col-md-12"><br><span asp-validation-for="Date" class=" alert-danger"></span></div>
                    <div class="col-md-1"></div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Поверяемый прибор:</div>
                    <div class="col-md-5" style="text-align: left;"><label id="NameSensor"> </label></div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Заводской номер:</div>
                    <div class="col-md-5" style="text-align: left;"><label id="Fab_Num"></label></div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Номер в госреестре:</div>
                    <div class="col-md-5" style="text-align: left;"><label id="ReestrNumSensor"></label></div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Максимальное давление,МПа:</div>
                    <div class="col-md-5" style="text-align: left;" id="37">Pmax_select</div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-2"></div>
                    <div class="col-md-4" style="text-align: right;">Допускаемая основная погрешность, %:</div>
                    <div class="col-md-5" style="text-align: left;" id="47">Pog_select</div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Методика поверки:</div>
                    <div class="col-md-5" style="text-align: left;"><label id="MetodikaSensor"></label></div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Средства поверки:</div>
                    <div class="col-md-5" style="text-align: left;"><label id="ListTools"></label></div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Условия поверки:</div>
                    <div class="col-md-5" style="text-align: left;"><label id="Nach_Usloviaj">@Model.NachUsloviaj</label></div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-3"></div>
                    <div class="col-md-3" style="text-align: right;">Заказчик:</div>
                    <div class="col-md-5" style="text-align: left;">_______________________________________________________________</div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-1"></div>
                    <div class="col-md-5" style="text-align: right;">Номер наклейки предыдущей поверки:</div>
                    <div class="col-md-5" style="text-align: left;">___________________________________     _________________<font style="font-size: 0.8em;">(при наличии)</font></div>
                    <div class="col-md-1"> </div>

                    <div class="col-md-1"> </div>
                    <div class="col-md-5" style="text-align: right;">Результат поверки:</div>
                    <div class="col-md-5" style="text-align: left;">внешний осмотр - <b> Соответствует</b></div>
                    <div class="col-md-3"> </div>

                    <div class="col-md-12"> </div>

                    <div class="col-md-1"> </div>
                    <div class="col-md-10">
                        <div class="row">
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;"><b>Поверочные<br>точки, МПа</b></div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;"><b>Показания<br>эталона, МПа</b></div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;"><b>Расчетный<br>сигнал,мА</b></div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;"><b>Выходной,<br>сигнал, мА</b></div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;"><b>Погрешность,%</b></div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;"><b>Вариация,%</b></div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="11">11</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="12">12</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="13">13</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="14">14</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="15">15</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="_16"> </div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="21">21</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="22">22</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="23">23</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="24">24</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="25">25</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="_26"> </div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="31">31</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="32">32</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="33">33</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="34">34</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="35">35</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="_36"> </div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="41">41</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="42">42</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="43">43</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="44">44</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="45">45</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="_46"> </div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="51">51</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="52">52</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="53">53</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="54">54</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="55">55</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="56">56</div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="61">61</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="62">62</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="63">63</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="64">64</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="65">65</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="66">66</div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="71">71</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="72">72</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="73">73</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="74">74</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="75">75</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="76">76</div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="81">81</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="82">82</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="83">83</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="84">84</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="85">85</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="86">86</div>

                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="91">91</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="92">92</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="93">93</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="94">94</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="95">95</div>
                            <div class="col-md-2" style="border: 1px solid #555;text-align: center;font-size:0.6em;" id="96">96</div>

                            <div class="col-md-5"> </div>
                            <div class="col-md-3" style="text-align: right;font-size:0.8em;">Наибольшая погрешность: </div>
                            <div class="col-md-1" style="text-align: left;font-size:0.8em;" id="16">0.012%</div>
                            <div class="col-md-2" style="text-align: right;font-size:0.8em;">Наибольшая вариация: </div>
                            <div class="col-md-1" style="text-align: left;font-size:0.8em;" id="26">0.002%</div>

                            <div class="col-md-12"> </div>

                            <div class="col-md-1"></div>
                            <div class="col-md-2" style="text-align: right;">Заключение: </div>
                            <div class="col-md-2" style="text-align: left;"><b> ГОДЕН</b></div>
                            <div class="col-md-3" style="text-align: right;"></div>
                            <div class="col-md-2" style="text-align: left;">Дата поверки:</div>
                            <div class="col-md-1" style="text-align: left;" id="DatePov">29.12.2023</div>
                            <div class="col-md-1"></div>

                            <div class="col-md-4" style="text-align: right;">Поверитель:</div>
                            <div class="col-md-4" style="text-align: center; align: center;">
                                <img id="profilePicture" style="width:90px; object-fit:cover; margin-top: -20px;" src="data:image/*;base64,@(Convert.ToBase64String(ViewBag.us.ProfilePicture))">
                            </div>
                            <div class="col-md-4" style="text-align: left;">@ViewBag.us.FirstName</div>

                            <div class="col-md-4"></div>
                            <div class="col-md-4" style="text-align: center; font-size: 0.6em;">подпись</div>
                            <div class="col-md-4" style="text-align: left; font-size: 0.6em;">      ФИО</div>

                            <div class="col-md-12"></div>
                        </div>
                    </div>
                    <div class="col-md-1"></div>
                </div>
            </div>
            @* Право *@
            <div class="col-md-4">
                <div class="row" style="font-size: 0.8em;">
                    <div class="col-md-1"></div>
                    <div class="col-md-10">
                        <input type="hidden" id="id_measurmentTool" asp-for="id_measurmentTool" name="id_measurmentTool" value="@ViewBag.SemsorId" />
                        <input type="hidden" id="Id_User" name="Id_User" value="@ViewBag.Id_User" />
                        <input type="hidden" id="JSON_Table" name="JSON_Table" asp-for="JSON_Table" value="" />
                        <input type="hidden" id="Num_Protokol" name="Num_Protokol" asp-for="Num_Protokol" value="" />
                    </div>
                    <div class="col-md-1"></div>

                    <div class="col-md-12" style="text-align: right; vertical-align: middle;">
                        <select size="1" id="Id_Sensor" name="Id_Sensor" class="form-control" asp-for="Id_Sensor" asp-items="ViewBag.SensorNameSelect" onchange="Pog_select(this)">
                            <option>Выберите датчик давления</option>
                        </select>
                        <span asp-validation-for="Id_Sensor" class="field-validation-error text-danger" data-valmsg-replace="true">Выберите датчик давления</span>
                    </div>

                    <div class="col-md-12" style="text-align: left;">Условия поверки:</div>
                    <div class="col-md-12">
                        <textarea style="width: 100%; scroll: hiden;" rows="2" id="NachUsloviaj" name="NachUsloviaj" asp-for="NachUsloviaj"></textarea>
                        <span asp-validation-for="NachUsloviaj" class=" alert-danger"></span>
                    </div>
                    <div class="col-md-12"></div>

                    <div class="col-md-3" style="text-align: left;">Давление,МПа </div>
                    <div class="col-md-3">
                        <select name="SP_Mpi" id="SP_Mpi" asp-for="SP_Mpi" class="form-control" style="font-size: 0.8em;">
                            <option value="1e-1">0.1</option>
                            <option value='6e-1'>0.6</option>
                            <option value='8e-1'>0.8</option>
                            <option value="1e0">1.0</option>
                            <option value="16e-1">1.6</option>
                        </select>
                        <span asp-validation-for="SP_Mpi"></span>
                    </div>
                    <div class="col-md-3" style="text-align: left;">Тока, мА:</div>
                    <div class="col-md-3">
                        <select name="SP_Tok" id="SP_Tok" class="form-control" asp-for="SP_Tok" style="font-size: 0.8em;">
                            <option value="3">0 - 5</option>
                            <option value="2">0 - 20</option>
                            <option value="1">4 - 20</option>

                        </select>
                        <span asp-validation-for="SP_Tok" class=" alert-danger"></span>
                    </div>

                    <div class="col-md-3" style="text-align: left;">Погрешность,%:</div>
                    <div class="col-md-3">
                        <select name="SP_Pogr" id="SP_Pogr" asp-for="SP_Pogr" class="form-control" style="font-size: 0.8em;">
                            <option value="5e-2">0.5</option>
                            <option value="1e0">1.0</option>
                            <option value="2e0">2.0</option>
                        </select>
                        <span asp-validation-for="SP_Pogr" class=" alert-danger"></span>
                    </div>
                    <div class="col-md-6" style="alignt: left;">
                        Заводской номер:
                        <input style="width: 50%; align: right;" id="FabNum" type="text" asp-for="Fab_Num" />
                        <div class="col-md-12"><br><span asp-validation-for="Fab_Num" class=" alert-danger"></span></div>
                    </div>

                </div>
            </div>
        </div>
    </div>
    <button type="submit" class="btn btn-sm btn-danger">
        Создать
    </button>
</form>
<form asp-action="SP_Archive" asp-route-id="3" method="post">
    <button type="submit" class="btn btn-sm btn-danger">
        Архив
    </button>
</form>
