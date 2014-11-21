   <img class="image" t-att-src="'data:image/png;base64,%s' % res_company.logo" style="border:auto;"/>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-xs-12 mt32">
                            <table class="table table-condensed" style="border-bottom: 3px solid black !important;"><thead><th> </th></thead></table>
                            <img t-att-src="'/report/barcode/?type=%s&amp;value=%s&amp;width=%s&amp;height=%s' % ('Code128', o.name, 600, 100)" style="width:300px;height:50px"/>
                            <p class="text-center" t-field="o.name"></p>